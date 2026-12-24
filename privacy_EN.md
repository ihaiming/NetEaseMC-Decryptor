# Privacy Policy

**Effective Date: 2026-12-24**

> This English version is machine-translated using DeepSeek for reference only. In case of any discrepancy or ambiguity, the Chinese version shall prevail. For the authoritative version, please refer to the [Chinese version](privacy.html).

## 1. Introduction

1.1 This Privacy Policy applies to the Minecraft NetEase Edition Save Decryption Tool (hereinafter referred to as "this Tool") and is intended to explain how this Tool handles information related to you.

1.2 The core design principle of this Tool is: **all decryption operations are performed locally in your browser, and save files are never uploaded to any server.** This Policy explains how this principle is implemented.

1.3 By using this Tool, you acknowledge that you have read and understood this Privacy Policy.

## 2. Information We Collect

2.1 **Save Files**: This Tool **does not** collect, upload, store, or view your save files. All file processing is performed locally in your browser.

2.2 **Personal Information**: This Tool **does not require** you to provide any personally identifiable information (such as name, email address, phone number, etc.), nor does it offer account registration or login functions.

2.3 **Decryption Results**: Decrypted files also exist only on your local device. You download them yourself or overwrite the original files. This Tool cannot access them.

2.4 **Other Information**: This Tool does not use any analytics, advertising, or user-tracking services, and does not actively collect device identifiers, browsing history, or other personal information.

## 3. Local Storage and Cookies

3.1 This Tool uses **localStorage** and **Cookies** to store the following local preferences:

- **localStorage key `fsApiPseudoUnsupported`**: records the result of the browser folder selection capability check to avoid repeated detection;
- **Cookie `version_ignore_forever`**: records the version number for which you chose "Don't remind again", valid for 3650 days;
- **Cookie `version_last_remind`**: records the time when you chose "Remind me later (24h)", valid for 1 day.

3.2 The above information is stored only in your browser locally and is used to provide the corresponding functions. It is not uploaded or shared with third parties.

3.3 You can clear this local storage and these cookies through your browser settings. After clearing, the related reminders and compatibility detection will run again, but the decryption functions themselves are not affected.

## 4. Version Check Requests

4.1 This Tool requests the public **version.json** file from the project server to check whether a new version is available.

4.2 This request does not contain your save content, account information, or browsing history. As with any network request, your browser sends basic technical information such as your IP address, User-Agent, and Referer (if sent by the browser) to the server, which may record this information solely to obtain version information and for basic operation and maintenance.

4.3 During the request, the server may record basic access logs (see Section 5).

## 5. Server Logs

5.1 The server hosting this Tool and version.json may automatically record routine access logs, including but not limited to:

- IP address;
- Access time;
- Browser type (User-Agent);
- The specific requested path.

5.2 These logs are used only for basic operation and maintenance, troubleshooting, and security protection. They are not used to identify individuals and are not shared with any third party.

5.3 The retention period of logs is determined by the server hosting provider. The Project Author does not actively collect or analyze these logs.

## 6. Third-Party Services

6.1 The pages of this Tool actually load the following third-party resources:

- **JSZip** (`cdnjs.cloudflare.com`, a CDN provided by Cloudflare): used to process ZIP files locally in the browser;
- **Google Fonts** (`fonts.googleapis.com`, `fonts.gstatic.com`): used to load page fonts.

6.2 When loading these resources, your browser sends requests to the corresponding third-party servers. These requests may include technical information such as your IP address, User-Agent, and Referer, and the third parties may record logs under their own policies and privacy rules. These services may be located outside China, so requests to them may involve cross-border transfer of information such as IP addresses. The Project Author cannot control how third parties handle this information.

6.3 If you do not wish to communicate with these third-party servers, you can save the page and dependencies such as JSZip locally and use the Tool offline. When offline, version checking is unavailable (without affecting decryption); ZIP decryption requires JSZip to be provided locally, and folder decryption does not depend on JSZip.

## 7. Data Security

7.1 Because save files never leave your browser, this Tool fundamentally reduces the risk of data leakage.

7.2 Nevertheless, please take good care of your save files and decrypted files. This Tool cannot protect your local device from malware, trojans, or unauthorized access.

## 8. Children's Privacy

8.1 This Tool does not collect any personally identifiable information, and therefore does not involve the collection of children's privacy data.

8.2 If you are a minor, please use this Tool under the guidance of a guardian.

## 9. Policy Changes

9.1 This Privacy Policy may be updated at any time. Updates will be posted on this page together with a revised effective date.

9.2 In the event of significant changes, the Project Author may notify users through version update reminders or other means.

9.3 Continued use of this Tool constitutes acceptance of the modified Privacy Policy.

## 10. Contact Us

10.1 If you have any questions, comments, or suggestions about this Privacy Policy, please contact us via the [Contact Us](https://hm0.top/start-page.html) page or the project's GitHub Issues page.
