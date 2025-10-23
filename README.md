# facebook_video_downloader.py

from selenium import webdriver
from selenium.webdriver.chrome.service import Service
from selenium.webdriver.common.by import By
from webdriver_manager.chrome import ChromeDriverManager
import time
import requests
import os

# Setup Chrome Driver
options = webdriver.ChromeOptions()
options.add_argument("--headless")  # Run in background
driver = webdriver.Chrome(service=Service(ChromeDriverManager().install()), options=options)

# Input
page_url = input("Enter Facebook Page or Profile URL: ")
folder_name = input("Enter folder name to save videos: ")

# Create folder
os.makedirs(folder_name, exist_ok=True)

# Open Page
driver.get(page_url)
time.sleep(5)

# Scroll to load videos
for _ in range(5):
    driver.execute_script("window.scrollTo(0, document.body.scrollHeight);")
    time.sleep(3)

# Find video links
videos = driver.find_elements(By.TAG_NAME, "video")

print(f"[+] Found {len(videos)} videos.")

# Download each video
for i, video in enumerate(videos):
    src = video.get_attribute("src")
    if src:
        print(f"[+] Downloading video {i+1}...")
        response = requests.get(src)
        with open(f"{folder_name}/video_{i+1}.mp4", "wb") as f:
            f.write(response.content)
    else:
        print(f"[-] Video {i+1} has no source.")

driver.quit()
print("[✔] All videos downloaded.")