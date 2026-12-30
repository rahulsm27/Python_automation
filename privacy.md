# Privacy Policy — Python Shorts Automation

**Effective date:** December 30, 2026

Python Shorts Automation is a personal project that automates the creation and publishing of educational Python videos.

This Privacy Policy explains how the application accesses and handles information when using Google and YouTube services.

### 1. Information Accessed

The application accesses Google account information through Google OAuth 2.0.

It requests the following YouTube permissions:

- `youtube.upload` — to upload videos to the owner's YouTube channel.
- `youtube` — to manage playlists and add uploaded videos to selected playlists.

The application does not request access to Gmail, Google Drive, contacts, or other unrelated Google services.

### 2. How Information Is Used

Google account authorization is used exclusively to:

- Upload educational videos to the owner's YouTube channel.
- Add uploaded videos to selected YouTube playlists.
- Maintain the publishing workflow.

The application does not sell, rent, or share Google account information with third parties for advertising or marketing.

### 3. Data Storage and Security

OAuth credentials and API keys are stored securely using GitHub Actions Secrets.

The application uses an OAuth refresh token to authenticate scheduled publishing operations without requiring repeated manual authorization.

Video scripts, publishing metadata, and publishing history may be stored in the project's GitHub repository.

### 4. Third-Party Services

The application integrates with:

- **Google YouTube Data API:** For video uploads and playlist management.
- **Anthropic Claude API:** For generating educational video scripts.
- **GitHub Actions:** For scheduled automation and workflow execution.

These services process information according to their respective privacy policies and terms.

### 5. Data Retention and Deletion

The application does not maintain a separate database of Google account information.

The owner can revoke the application's Google account access at any time through their Google Account security settings.

Previously uploaded YouTube videos can be managed or deleted directly through YouTube Studio.

### 6. Children's Privacy

This application is not designed to collect personal information from children.

### 7. Changes to This Policy

This Privacy Policy may be updated when application functionality or data-handling practices change.

### 8. Contact

For questions regarding this Privacy Policy, contact:

**Project Owner:** [Your Name]

**Email:** [Your Email Address]

**Last updated:** December 30, 2026
