# NJ-code
Agreement NJ Child
"""
Main scraper orchestration with automatic proxy authentication
"""
 
import os
import time
import csv
from datetime import datetime
from PySide6.QtCore import QThread, Signal
from selenium import webdriver
from selenium.webdriver.firefox.service import Service
from selenium.webdriver.firefox.options import Options
from selenium.webdriver.common.by import By
from selenium.webdriver.support import expected_conditions as EC
from selenium.webdriver.support.ui import WebDriverWait, Select
from selenium.common.exceptions import NoSuchElementException, TimeoutException
 
from scraper.auth import login, check_still_logged_in
from scraper.providers import get_provider_list, navigate_to_provider
from scraper.agreements import (
    navigate_to_agreement_search,
    extract_child_info,
    extract_agreement_data,
    bulk_write_agreements_to_csv
)
from utils.logger import get_logger
from utils.helpers import get_run_code, get_output_csv_path, add_run_to_history
 
logger = get_logger("scraper")
 
class ScraperThread(QThread):
    """Thread for running the scraper with proxy authentication"""
   
    progress = Signal(int, int)
    status_update = Signal(str)
    stats_update = Signal(dict)
    log_message = Signal(str, str)
    finished = Signal(bool, str)
   
    def __init__(self, config, credentials):
        super().__init__()
        self.config = config
        self.credentials = credentials
        self.should_stop = False
        self.driver = None
        self.run_code = get_run_code()
        self.csv_file = None
       
        self.stats = {
            'providers_total': 0,
            'providers_processed': 0,
            'agreements_total': 0,
            'errors': 0
        }
   
    def stop(self):
        """Request stop of scraping"""
        self.should_stop = True
        self.log("Stop requested by user", "INFO")
        if self.driver:
            try:
                self.driver.quit()
            except:
                pass
   
    def log(self, message, level="INFO"):
        """Send log message to UI"""
        logger.log(getattr(logger, level.lower(), logger.info).__self__.level, message)
        self.log_message.emit(message, level)
   
    def run(self):
        """Main scraper execution"""
        try:
            self.log("Starting scraper...", "INFO")
            self.status_update.emit("Initializing...")
           
            # Setup output
            output_dir = self.config.get('output_directory', 'output')
            os.makedirs(output_dir, exist_ok=True)
            self.csv_file = get_output_csv_path(output_dir, self.run_code)
           
            # Initialize CSV
            self.initialize_csv()
           
            # Setup browser with proxy
            self.log("Setting up browser...", "INFO")
            self.driver = self.setup_driver()
            if not self.driver:
                self.finished.emit(False, "Failed to initialize browser. Check Firefox installation and geckodriver.")
                return
           
            # Login
            self.status_update.emit("Logging in...")
            self.log("Attempting login...", "INFO")
           
            if not login(self.driver, "https://www.echildcarenj.org/eccpw/",
                        self.credentials[0], self.credentials[1]):
                self.finished.emit(False, "Login failed. Check your credentials.")
                return
           
            self.log("Login successful", "INFO")
           
            # Get provider list
            self.status_update.emit("Loading providers...")
            self.log("Retrieving provider list...", "INFO")
           
            providers = get_provider_list(self.driver)
            if not providers:
                self.finished.emit(False, "No providers found in your account.")
                return
           
            self.stats['providers_total'] = len(providers)
            self.log(f"Found {len(providers)} providers", "INFO")
            self.stats_update.emit(self.stats)
           
            # Process each provider
            for idx, provider in enumerate(providers):
                if self.should_stop:
                    self.log("Scraping stopped by user", "WARNING")
                    break
               
                self.progress.emit(idx, len(providers))
                self.status_update.emit(f"Processing: {provider['name']}")
                self.log(f"Processing provider {idx+1}/{len(providers)}: {provider['name']}", "INFO")
               
                success = self.process_provider(provider)
               
                if success:
                    self.stats['providers_processed'] += 1
                else:
                    self.stats['errors'] += 1
               
                self.stats_update.emit(self.stats)
               
                # Check session
                if not check_still_logged_in(self.driver):
                    self.log("Session expired, re-logging in...", "WARNING")
                    if not login(self.driver, "https://www.echildcarenj.org/eccpw/",
                                self.credentials[0], self.credentials[1]):
                        self.finished.emit(False, "Session expired and re-login failed.")
                        return
           
            # Complete
            self.progress.emit(self.stats['providers_processed'], self.stats['providers_total'])
           
            status = "Success" if self.stats['errors'] == 0 else "Partial"
            add_run_to_history(
                self.run_code,
                status,
                self.stats['providers_processed'],
                self.stats['agreements_total'],
                self.stats['errors'],
                self.csv_file
            )
           
            self.log(f"Scraping completed! Processed {self.stats['providers_processed']} providers, "
                    f"extracted {self.stats['agreements_total']} agreements", "INFO")
           
            self.finished.emit(True, f"Completed! Saved to:\n{self.csv_file}")
           
        except Exception as e:
            error_msg = f"Unexpected error: {str(e)}"
            self.log(error_msg, "ERROR")
            logger.exception("Scraper error")
            self.finished.emit(False, error_msg)
       
        finally:
            if self.driver:
                try:
                    self.driver.quit()
                    self.log("Browser closed", "INFO")
                except:
                    pass
   
    def setup_driver(self):
        """Setup Firefox with proxy authentication"""
        try:
            options = Options()
           
            # CRITICAL FIX: Set Firefox binary path
            firefox_binary = self.config.get_firefox_binary()
            if firefox_binary:
                options.binary_location = firefox_binary
                self.log(f"Using Firefox binary: {firefox_binary}", "INFO")
            else:
                self.log("Firefox binary not found. Please check your installation.", "ERROR")
                return None
           
            # Headless mode
            if self.config.get('headless_mode', False):
                options.add_argument('--headless')
                options.add_argument('--window-size=1920,1080')
                self.log("Running in headless mode", "INFO")
           
            # Stability options
            options.add_argument('--disable-gpu')
            options.add_argument('--no-sandbox')
            options.add_argument('--disable-dev-shm-usage')
           
            # Download preferences
            options.set_preference("browser.download.folderList", 2)
            options.set_preference("browser.download.manager.showWhenStarting", False)
            options.set_preference("browser.helperApps.neverAsk.saveToDisk", "text/csv,application/csv")
           
            # Timeouts
            timeout = self.config.get('page_load_timeout', 30000)
            options.set_preference("page.load.timeout", timeout)
           
            # Proxy configuration with authentication
            proxy_config = self.config.get_proxy_config()
            if proxy_config and proxy_config.get('enabled'):
                host = proxy_config['host']
                port = proxy_config['port']
                username = proxy_config.get('username', '')
                password = proxy_config.get('password', '')
               
                if username and password:
                    # HTTP/HTTPS proxy with authentication
                    options.set_preference("network.proxy.type", 1)
                    options.set_preference("network.proxy.http", host)
                    options.set_preference("network.proxy.http_port", int(port))
                    options.set_preference("network.proxy.ssl", host)
                    options.set_preference("network.proxy.ssl_port", int(port))
                    options.set_preference("network.proxy.no_proxies_on", "")
                   
                    # SOCKS proxy for authentication support
                    options.set_preference("network.proxy.socks", host)
                    options.set_preference("network.proxy.socks_port", int(port))
                    options.set_preference("network.proxy.socks_version", 5)
                    options.set_preference("network.proxy.socks_username", username)
                    options.set_preference("network.proxy.socks_password", password)
                   
                    # Auto-dismiss authentication dialogs
                    options.set_preference("network.http.prompt-temp-redirect", False)
                    options.set_preference("network.automatic-ntlm-auth.trusted-uris", host)
                    options.set_preference("signon.autologin.proxy", True)
                   
                    self.log(f"Using proxy: {host}:{port} (authenticated)", "INFO")
                else:
                    # Proxy without authentication
                    options.set_preference("network.proxy.type", 1)
                    options.set_preference("network.proxy.http", host)
                    options.set_preference("network.proxy.http_port", int(port))
                    options.set_preference("network.proxy.ssl", host)
                    options.set_preference("network.proxy.ssl_port", int(port))
                   
                    self.log(f"Using proxy: {host}:{port}", "INFO")
            else:
                self.log("No proxy configured, using direct connection", "INFO")
           
            # Create driver with geckodriver
            geckodriver_path = "./geckodriver.exe" if os.name == 'nt' else "./geckodriver"
            service = Service(geckodriver_path)
            driver = webdriver.Firefox(service=service, options=options)
            driver.set_page_load_timeout(30)
           
            self.log("Browser initialized successfully", "INFO")
            return driver
           
        except Exception as e:
            self.log(f"Failed to setup driver: {str(e)}", "ERROR")
            logger.exception("Driver setup failed")
            return None
   
    def initialize_csv(self):
        """Initialize CSV file with headers"""
        fieldnames = [
            "Provider", "Provider ID", "Provider Address", "Provider City", "Provider State",
            "Last Name", "First Name", "Case #", "Child #", "Child DOB",
            "Address", "City", "State", "Zip", "County", "Phone",
            "Agreement #", "Status", "Received Date", "Start Date", "End Date",
            "Authorized Care", "Weekly Full Time Days", "Adjusted Full Time Rate",
            "Weekly Part Time Days", "Adjusted Part Time Rate", "Daily Copay",
            "Eligibility Type", "Care Level Code"
        ]
       
        try:
            with open(self.csv_file, 'w', newline='', encoding='utf-8') as f:
                writer = csv.DictWriter(f, fieldnames=fieldnames)
                writer.writeheader()
            self.log(f"CSV file initialized: {self.csv_file}", "INFO")
        except Exception as e:
            self.log(f"Failed to initialize CSV: {str(e)}", "ERROR")
   
    def process_provider(self, provider):
        """Process a single provider"""
        try:
            if not navigate_to_provider(self.driver, provider):
                self.log(f"Failed to navigate to provider: {provider['name']}", "ERROR")
                return False
           
            eligibility_types = self.config.get('eligibility_types', [])
           
            for elig_type in eligibility_types:
                if self.should_stop:
                    break
               
                self.status_update.emit(f"{provider['name']} - {elig_type}")
                self.log(f"Searching {elig_type} for {provider['name']}", "INFO")
               
                if not navigate_to_agreement_search(self.driver):
                    self.log(f"Failed to navigate to search for {elig_type}", "WARNING")
                    continue
               
                success = self.search_and_extract(provider, elig_type)
               
                if not success:
                    self.log(f"Failed to search {elig_type}", "WARNING")
               
                time.sleep(1)
           
            return True
           
        except Exception as e:
            self.log(f"Error processing provider {provider['name']}: {str(e)}", "ERROR")
            return False
   
    def search_and_extract(self, provider, eligibility_type):
        """Search and extract agreements"""
        try:
            eligibility_dropdown = WebDriverWait(self.driver, 10).until(
                EC.presence_of_element_located((By.NAME, "eligibilityType"))
            )
            select = Select(eligibility_dropdown)
            select.select_by_value(eligibility_type)
            time.sleep(1)
           
            search_button = WebDriverWait(self.driver, 10).until(
                EC.element_to_be_clickable((By.XPATH,
                    "//a[contains(@onClick, 'javascript:document.authSearchform.submit();')]"))
            )
            search_button.click()
           
            WebDriverWait(self.driver, 15).until(
                EC.any_of(
                    EC.presence_of_element_located((By.ID, "provider_auth_search")),
                    EC.presence_of_element_located((By.XPATH, "//td[contains(text(), 'No records found')]")),
                    EC.presence_of_element_located((By.ID, "flash"))
                )
            )
           
            try:
                flash = self.driver.find_element(By.ID, "flash")
                if "no agreements matching" in flash.text.lower():
                    self.log(f"No agreements found for {eligibility_type}", "INFO")
                    return True
            except NoSuchElementException:
                pass
           
            return self.process_search_results(provider, eligibility_type)
           
        except Exception as e:
            self.log(f"Search failed for {eligibility_type}: {str(e)}", "ERROR")
            return False
   
    def process_search_results(self, provider, eligibility_type):
        """Process search results"""
        agreements_buffer = []
        buffer_size = self.config.get('buffer_size', 500)
       
        try:
            current_page = 1
            has_more_pages = True
           
            while has_more_pages and not self.should_stop:
                self.log(f"Processing page {current_page} for {eligibility_type}", "INFO")
               
                rows = self.driver.find_elements(
                    By.XPATH,
                    "//table[@id='provider_auth_search']/tbody/tr[not(contains(@class, 'header'))]"
                )
               
                for i in range(len(rows)):
                    if self.should_stop:
                        break
                   
                    current_rows = self.driver.find_elements(
                        By.XPATH,
                        "//table[@id='provider_auth_search']/tbody/tr[not(contains(@class, 'header'))]"
                    )
                   
                    if i >= len(current_rows):
                        break
                   
                    row = current_rows[i]
                    cells = row.find_elements(By.TAG_NAME, "td")
                   
                    if len(cells) >= 7:
                        child_data = {
                            "Last Name": cells[0].text.strip(),
                            "First Name": cells[1].text.strip(),
                            "Case #": cells[2].text.strip(),
                            "Child #": cells[3].text.strip(),
                            "Agreement #": cells[4].text.strip(),
                            "Start Date": cells[5].text.strip(),
                            "End Date": cells[6].text.strip(),
                        }
                       
                        try:
                            detail_link = row.find_element(
                                By.XPATH,
                                ".//a[contains(@href, '/eccpw/auth/auth_detail.client')]"
                            )
                            detail_link.click()
                           
                            WebDriverWait(self.driver, 15).until(
                                EC.any_of(
                                    EC.presence_of_element_located((By.XPATH, "//font[contains(text(), 'Agreement - Profile')]")),
                                    EC.presence_of_element_located((By.XPATH, "//table[@id='content_table']"))
                                )
                            )
                           
                            page_html = self.driver.page_source
                            child_info = extract_child_info(page_html)
                            agreements_list = extract_agreement_data(page_html)
                           
                            for agreement_data in agreements_list:
                                record = {
                                    "Provider": provider.get('name', ''),
                                    "Provider ID": provider.get('id', ''),
                                    "Provider Address": provider.get('address', ''),
                                    "Provider City": provider.get('city', ''),
                                    "Provider State": provider.get('state', ''),
                                    "Last Name": child_data.get("Last Name", ""),
                                    "First Name": child_data.get("First Name", ""),
                                    "Case #": child_data.get("Case #", ""),
                                    "Child #": child_data.get("Child #", ""),
                                    "Child DOB": child_info.get("Child DOB", ""),
                                    "Address": child_info.get("Address", ""),
                                    "City": child_info.get("City", ""),
                                    "State": child_info.get("State", ""),
                                    "Zip": child_info.get("Zip", ""),
                                    "County": child_info.get("County", ""),
                                    "Phone": child_info.get("Phone", ""),
                                    "Agreement #": agreement_data.get("Agreement #", ""),
                                    "Status": agreement_data.get("Status", ""),
                                    "Received Date": agreement_data.get("Received Date", ""),
                                    "Start Date": agreement_data.get("Start Date", ""),
                                    "End Date": agreement_data.get("End Date", ""),
                                    "Authorized Care": agreement_data.get("Authorized Care", ""),
                                    "Weekly Full Time Days": agreement_data.get("Weekly Full Time Days", ""),
                                    "Adjusted Full Time Rate": agreement_data.get("Adjusted Full Time Rate", ""),
                                    "Weekly Part Time Days": agreement_data.get("Weekly Part Time Days", ""),
                                    "Adjusted Part Time Rate": agreement_data.get("Adjusted Part Time Rate", ""),
                                    "Daily Copay": agreement_data.get("Daily Copay", ""),
                                    "Eligibility Type": agreement_data.get("Eligibility Type", ""),
                                    "Care Level Code": agreement_data.get("Care Level Code", "")
                                }
                               
                                agreements_buffer.append(record)
                                self.stats['agreements_total'] += 1
                           
                            if len(agreements_buffer) >= buffer_size:
                                bulk_write_agreements_to_csv(self.csv_file, agreements_buffer)
                                self.log(f"Saved {len(agreements_buffer)} agreements", "INFO")
                                agreements_buffer = []
                                self.stats_update.emit(self.stats)
                           
                            self.driver.back()
                            WebDriverWait(self.driver, 15).until(
                                EC.presence_of_element_located((By.ID, "provider_auth_search"))
                            )
                           
                        except Exception as detail_error:
                            self.log(f"Error processing detail: {str(detail_error)}", "WARNING")
                            continue
               
                # Check for next page
                try:
                    next_button = self.driver.find_element(
                        By.XPATH,
                        f"//a[contains(@href, \"javascript:jQuery.jmesa.setPageToLimit('provider_auth_search','{current_page+1}')\")]"
                    )
                    next_button.click()
                    time.sleep(2)
                    current_page += 1
                except NoSuchElementException:
                    has_more_pages = False
           
            if agreements_buffer:
                bulk_write_agreements_to_csv(self.csv_file, agreements_buffer)
                self.log(f"Saved final {len(agreements_buffer)} agreements", "INFO")
                self.stats_update.emit(self.stats)
           
            return True
           
        except Exception as e:
            self.log(f"Error processing results: {str(e)}", "ERROR")
            if agreements_buffer:
                bulk_write_agreements_to_csv(self.csv_file, agreements_buffer)
            return False
 
