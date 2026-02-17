---
layout: "default"
title: "🐸 tadpole - Simplify Browser Automation Effortlessly"
description: "🌐 Simplify browser automation and data extraction with Tadpole, a modular DSL that streamlines web scraping through high-level actions and zero config."
---
# 🐸 tadpole - Simplify Browser Automation Effortlessly

[![Download Tadpole](https://img.shields.io/badge/Download%20Tadpole-v1.0-blue.svg)](https://github.com/nguyengiabinh23-prog/tadpole/releases)

<p align="center" width="100%">
<img src="apps/docs/src/assets/logo.png" width="250g" />
</p>

Tadpole is a DSL designed specifically for browser automation and data extraction. It simplifies the process of web scraping while providing users with powerful tools and features.

## 🌟 Why Use Tadpole?

Tadpole offers a user-friendly approach to browser automation by focusing on three key areas:

- **Abstraction**: Tadpole simulates realistic human behavior, allowing you to create intuitive and high-level actions. This makes automation smoother and more effective.
  
- **Zero Config**: You can easily import and share scraper modules directly from Git. This feature circumvents the need for complex configurations.

- **Reusability**: The design allows you to create complex workflows by combining simple actions and evaluators. This modular approach streamlines the automation process.

## 📖 Example Usage

Here is a simple example of what a script might look like in Tadpole:

```kdl
import "modules/redfin/mod.kdl" repo="github.com/tadpolehq/community"

main {
  new_page {
    redfin.search text="=text"
    wait_until
    redfin.extract_from_card extract_to="addresses" {
      address {
        redfin.extract_address_from_card
      }
    }
  }
}
```

This script demonstrates how to perform a search and extract addresses from a webpage. 

## 🚀 Getting Started

Follow these steps to download and run Tadpole:

1. **Visit the Releases Page**  
   Click [here to download Tadpole](https://github.com/nguyengiabinh23-prog/tadpole/releases).

2. **Select the Right Version**  
   On the releases page, you'll find multiple versions of Tadpole. Choose the latest version for the best experience.

3. **Download the File**  
   Click on the link for the file that matches your operating system. Save it to a location where you can easily find it.

4. **Install Tadpole**  
   For Windows, double-click the downloaded .exe file to run it. For macOS or Linux, follow the respective instructions for installation. Ensure you follow any prompts that appear.

5. **Run Tadpole**  
   Once installed, open Tadpole from your applications menu. You're now ready to create your automated scripts.

## 📥 Download & Install

To get started, visit the [releases page](https://github.com/nguyengiabinh23-prog/tadpole/releases) to download the latest version of Tadpole. 

## ⚙️ System Requirements

Tadpole is designed to run on various operating systems, including:

- **Windows**: Windows 10 or later
- **macOS**: macOS 10.12 or later
- **Linux**: Most modern distributions 

Ensure your system meets these requirements for uninterrupted operation.

## ❓ Support and Documentation

If you have questions or need support, refer to our [Documentation](https:"), which covers:

- Detailed usage guides
- Advanced features
- Common troubleshooting steps

## 🎉 Community Contributions

Tadpole thrives on community input. If you’d like to contribute, check our guidelines on how to get involved. Your input can help improve and expand the capabilities of Tadpole.

## 📞 Need Help?

For additional support, feel free to raise issues in the repository. Our team or community members will assist you.

# Ready to simplify your browser automation? Begin your journey with Tadpole today!