# CurioSphere - WTB34O2

![Build Status](https://img.shields.io/github/actions/workflow/status/your_github_org/curiosphere/main.yml?branch=main&style=for-the-badge&logo=github)
![Test Coverage](https://img.shields.io/coveralls/github/your_github_org/curiosphere/main?style=for-the-badge&logo=coveralls)
![Ruby Version](https://img.shields.io/badge/Ruby-3.2.2-red?style=for-the-badge&logo=ruby)
![Rails Version](https://img.shields.io/badge/Rails-7.0.8-blue?style=for-the-badge&logo=rubyonrails)
![License](https://img.shields.io/github/license/your_github_org/curiosphere?style=for-the-badge)
![Contributors](https://img.shields.io/github/contributors/your_github_org/curiosphere?style=for-the-badge)
![GitHub Stars](https://img.shields.io/github/stars/your_github_org/curiosphere?style=for-the-badge&logo=github)

## Table of Contents

*   [About the Project](#about-the-project)
    *   [The Vision Behind CurioSphere](#the-vision-behind-curiosphere)
    *   [WTB34O2: Our Internal Identifier](#wtb34o2-our-internal-identifier)
*   [Key Features](#key-features)
*   [Technical Stack](#technical-stack)
*   [Getting Started](#getting-started)
    *   [Prerequisites](#prerequisites)
    *   [Local Installation](#local-installation)
        *   [1. Clone the Repository](#1-clone-the-repository)
        *   [2. Install Ruby Dependencies](#2-install-ruby-dependencies)
        *   [3. Install JavaScript Dependencies](#3-install-javascript-dependencies)
        *   [4. Database Setup](#4-database-setup)
        *   [5. Environment Variables](#5-environment-variables)
        *   [6. Start the Rails Server](#6-start-the-rails-server)
        *   [7. Access CurioSphere](#7-access-curiosphere)
*   [Usage Guide](#usage-guide)
    *   [Creating an Account](#creating-an-account)
    *   [Submitting a Curiosity](#submitting-a-curiosity)
    *   [Exploring Curiosities](#exploring-curiosities)
    *   [Interacting with the Community](#interacting-with-the-community)
*   [Running Tests](#running-tests)
*   [Database Schema Overview](#database-schema-overview)
*   [Deployment](#deployment)
*   [Future Enhancements & Roadmap](#future-enhancements--roadmap)
*   [Contributing](#contributing)
    *   [Reporting Issues](#reporting-issues)
    *   [Feature Requests](#feature-requests)
    *   [Code Contributions](#code-contributions)
    *   [Code of Conduct](#code-of-conduct)
*   [Meet the Team](#meet-the-team)
*   [License](#license)
*   [Acknowledgements](#acknowledgements)
*   [Support & Contact](#support--contact)

---

## About the Project

Welcome to **CurioSphere - WTB34O2**, your digital nexus for the wonderfully weird, the astonishingly arcane, and the beautifully bizarre! In a world saturated with the mundane, CurioSphere carves out a vibrant, community-driven space dedicated to the discovery, sharing, and discussion of truly unique items, fascinating facts, forgotten histories, and anything that sparks genuine curiosity.

Are you a collector of obscure artifacts? A historian of the overlooked? An artist with an unconventional vision? Or simply someone who delights in stumbling upon the unexpected? CurioSphere is built for you. It's a platform where every submission is a potential rabbit hole, every comment an invitation to a deeper dive, and every user a fellow traveler on the journey of wonder.

### The Vision Behind CurioSphere

Our core vision is to foster a global community united by a shared passion for the extraordinary. We believe that curiosity is the engine of discovery, and by providing a dedicated space, we can empower individuals to:

*   **Showcase their Unique Finds:** Whether it's a peculiar antique, a rare natural phenomenon captured on camera, an unusual skill, or an obscure piece of trivia, CurioSphere provides the perfect stage.
*   **Connect with Like-Minded Individuals:** Find others who share your niche interests, exchange knowledge, and collaborate on explorations of the unknown.
*   **Expand Their Horizons:** Discover new subjects, hidden histories, and incredible objects that you never knew existed, enriching your understanding of the world.
*   **Curate and Categorize the Uncategorizable:** Help us build an organized yet flexible repository for all things curious, making it easier for others to explore and learn.

CurioSphere is more than just a website; it's a movement towards celebrating the niche, valuing the unusual, and preserving the sense of wonder that often gets lost in the digital age.

### WTB34O2: Our Internal Identifier

You might notice the appended "WTB34O2" to our project name. This is our internal development codename, standing for "Wonder, Truth, Beauty, 34 Obscurities, 2 Discoveries." It's a whimsical nod to the essence of our project: the pursuit of wonder, the uncovering of truth, the appreciation of beauty, and the endless journey through countless obscurities to make profound discoveries. While the public knows us as CurioSphere, WTB34O2 serves as a reminder of our foundational principles within the development team.

## Key Features

CurioSphere is designed with a rich set of features to facilitate discovery and community interaction:

*   **Intuitive User Authentication & Profiles:** Powered by Devise, users can securely sign up, log in, and manage their unique profiles. Each profile serves as a personal gallery of submitted curiosities, activity feed, and a showcase of their contributions to the community.
*   **Curiosity Submission System:**
    *   **Rich Content Editor:** Users can submit new curiosities with detailed descriptions using a markdown-enabled text area.
    *   **High-Quality Image Uploads:** Leverage Active Storage for seamless and efficient uploading of multiple images (supporting various formats) to visually document each curiosity.
    *   **Categorization & Tagging:** Organize submissions with a flexible category system and user-generated tags, making discoveries more structured and searchable.
*   **Dynamic Discovery & Exploration:**
    *   **Homepage Feed:** A personalized and trending feed of curiosities from across the platform.
    *   **Advanced Search & Filtering:** Powerful search capabilities allowing users to find curiosities by keywords, categories, tags, submitters, and even specific date ranges.
    *   **Browse by Category/Tag:** Dedicated pages for exploring curiosities organized by their assigned categories and popular tags.
*   **Vibrant Community Interaction:**
    *   **Commenting System:** Engage in lively discussions on each curiosity page, fostering deeper understanding and sharing of insights.
    *   **Liking/Upvoting:** Express appreciation for remarkable curiosities, helping to surface high-quality content.
    *   **Following Users & Curiosities:** Stay updated on submissions from favorite contributors or track the evolving discussion around specific items.
    *   **Notifications:** Receive real-time alerts for new comments, likes, or when followed users submit new content.
*   **Responsive Design:** A fully responsive user interface ensures a consistent and enjoyable experience across all devices, from desktop browsers to mobile phones.
*   **Robust Administration Panel:** A dedicated dashboard for administrators to moderate content, manage users, oversee categories, and maintain the health of the platform (under development).
*   **Performance Optimized:** Focused on delivering a fast and smooth user experience through efficient database queries, optimized asset loading, and intelligent caching strategies.

## Technical Stack

CurioSphere is built on a modern, robust, and scalable technology stack, predominantly utilizing the power of Ruby on Rails:

*   **Backend Framework:**
    *   **Ruby on Rails 7.0.8:** The foundation of our application, providing convention over configuration and a powerful MVC architecture.
    *   **Ruby 3.2.2:** The latest stable version of the Ruby programming language, offering performance improvements and new features.
*   **Database:**
    *   **PostgreSQL:** A powerful, open-source object-relational database system known for its reliability, feature robustness, and performance.
*   **Authentication:**
    *   **Devise:** A flexible authentication solution for Rails, handling user registration, login, password recovery, and session management.
*   **Image Handling & Storage:**
    *   **Active Storage:** Rails' built-in solution for uploading files to a cloud storage service (e.g., Amazon S3, Google Cloud Storage, or locally for development).
    *   **ImageMagick / MiniMagick:** For efficient image processing, resizing, and optimizations upon upload.
*   **Frontend:**
    *   **HTML5, CSS3, JavaScript:** Standard web technologies for structuring content, styling, and interactivity.
    *   **Tailwind CSS:** A utility-first CSS framework for rapidly building custom designs without leaving your HTML.
    *   **Stimulus JS:** A modest JavaScript framework by Basecamp for adding behavior to HTML with minimal boilerplate, working seamlessly with Turbo.
    *   **Turbo (Hotwire):** Enhances the speed and responsiveness of the application by delivering HTML over the wire, reducing the need for extensive client-side JavaScript.
    *   **Webpack & Yarn:** For managing and compiling JavaScript assets.
*   **Background Processing:**
    *   **Sidekiq (and Redis):** For handling asynchronous tasks such as image processing, sending notifications, and other time-consuming operations without blocking the main application thread.
*   **Testing:**
    *   **RSpec:** A behavior-driven development (BDD) framework for Ruby, used for comprehensive unit, integration, and feature testing.
    *   **Capybara:** For simulating user interactions in web browsers during feature tests, ensuring the user interface works as expected.
    *   **Factory Bot:** For creating test data efficiently and reliably.
*   **Code Quality & Linting:**
    *   **RuboCop:** A Ruby static code analyzer and code formatter, ensuring consistency and adherence to best practices.
*   **Deployment:**
    *   **Docker & Docker Compose (for local development/CI):** Containerization for consistent environments.
    *   **Heroku / AWS / DigitalOcean (production):** Cloud platforms for scalable deployment.

## Getting Started

These instructions will get you a copy of the project up and running on your local machine for development and testing purposes.

### Prerequisites

Before you begin, ensure you have the following installed on your system:

*   **Ruby:** Version 3.2.2 or higher. We recommend using a Ruby version manager like `rbenv` or `RVM`.
    *   `ruby -v`
*   **Rails:** Version 7.0.x.
    *   `rails -v`
*   **Node.js:** Version 16.x or higher.
    *   `node -v`
*   **Yarn:** Version 1.22.x or higher.
    *   `yarn -v`
*   **PostgreSQL:** A robust relational database.
    *   `psql --version`
*   **ImageMagick:** A software suite to create, edit, compose, or convert bitmap images. Required by Active Storage for image processing.
    *   `magick -version` or `convert -version` (depending on your installation)
*   **Git:** For version control.
    *   `git --version`

### Local Installation

Follow these steps to get CurioSphere running on your local machine:

#### 1. Clone the Repository

First, clone the CurioSphere repository from GitHub to your local machine:

```bash
git clone https://github.com/your_github_org/curiosphere.git
cd curiosphere
```

#### 2. Install Ruby Dependencies

Install the required Ruby gems using Bundler:

```bash
bundle install
```

#### 3. Install JavaScript Dependencies

Install Node.js packages using Yarn:

```bash
yarn install
```

#### 4. Database Setup

CurioSphere uses PostgreSQL. Create your local database, run migrations, and seed it with initial data (optional, but recommended for development):

```bash
rails db:create
rails db:migrate
rails db:seed # This will populate your database with some initial users, categories, and curiosities for testing.
```

#### 5. Environment Variables

CurioSphere uses `credentials.yml.enc` for sensitive production configurations and relies on environment variables for local development.

*   **`RAILS_MASTER_KEY`**: If you want to decrypt `config/credentials.yml.enc` locally, you'll need the master key. This is usually stored securely and not committed to the repository. For development, you might not need to edit encrypted credentials directly.
*   **Cloud Storage**: If you plan to use an external storage service (like AWS S3) for Active Storage in development, configure your credentials in `config/storage.yml` and set the appropriate environment variables (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`, `AWS_BUCKET_NAME`). For purely local development, Active Storage defaults to `disk` storage.
*   **Mailers**: If you need to test email functionalities, set up your mailer configurations (e.g., for SendGrid, Mailgun, or local development tools like MailCatcher). Typically, this involves `MAILER_SENDER`, `MAILER_DOMAIN`, etc.

For development, you can create a `.env` file in the root directory (which is git-ignored) and add your variables there. For example:

```
# .env example
# Development-specific environment variables
MAILER_SENDER="no-reply@curiosphere.test"
# If using S3 locally (for testing active storage S3 integration)
# AWS_ACCESS_KEY_ID="your_dev_aws_access_key"
# AWS_SECRET_ACCESS_KEY="your_dev_aws_secret_key"
# AWS_REGION="your_dev_aws_region"
# AWS_BUCKET_NAME="your_dev_aws_bucket_name"
```

Remember to never commit your `.env` file to version control.

#### 6. Start the Rails Server

Finally, start the Rails development server:

```bash
rails server
```

If you are using Sidekiq for background jobs (e.g., for image processing, notifications), you should also start the Sidekiq worker in a separate terminal tab:

```bash
bundle exec sidekiq
```

#### 7. Access CurioSphere

Open your web browser and navigate to:

```
http://localhost:3000
```

You should now see the CurioSphere homepage!

## Usage Guide

CurioSphere is designed to be intuitive, but here's a quick guide to get you started on your journey of discovery.

### Creating an Account

1.  **Sign Up:** Click on the "Sign Up" or "Join CurioSphere" link in the navigation bar.
2.  **Fill Details:** Provide your desired username, email address, and a strong password.
3.  **Confirm (if configured):** Depending on the setup, you might receive a confirmation email. Click the link in the email to activate your account.
4.  **Complete Profile (Optional):** Once logged in, visit your profile page to add an avatar, a short bio, and links to your social media or personal website.

### Submitting a Curiosity

1.  **Click "Submit Curiosity":** Look for a prominent button (e.g., "Share Your Wonder", "Submit New Curiosity") usually in the navigation bar or on your profile.
2.  **Title & Description:** Give your curiosity a captivating title and write a detailed description. Use Markdown to format your text (bold, italics, lists, links).
3.  **Upload Images:** Click the "Add Images" button to upload high-quality photographs or illustrations that showcase your curiosity. You can upload multiple images.
4.  **Categories:** Select one or more relevant categories from the dropdown list that best describe your submission.
5.  **Tags:** Add specific keywords or tags (e.g., `antique`, `biology`, `oddity`, `history`) to further describe and organize your curiosity. These tags help others find your submission.
6.  **Preview & Publish:** Review your submission. Once satisfied, click "Publish" to share it with the CurioSphere community.

### Exploring Curiosities

*   **Homepage Feed:** The main page provides a dynamic feed of recently submitted and trending curiosities.
*   **Browse by Category:** Use the "Categories" menu to explore specific areas of interest (e.g., "Ancient Artifacts," "Natural Phenomena," "Unexplained Mysteries").
*   **Search Bar:** Utilize the powerful search bar at the top of the page. Type in keywords, tags, or even usernames to find exactly what you're looking for.
*   **Trending/Popular:** Check out the "Trending" or "Popular" sections to see what the community is currently most excited about.

### Interacting with the Community

*   **Likes/Upvotes:** On any curiosity page, click the "Like" or "Upvote" button to show your appreciation for a fascinating submission.
*   **Comments:** Share your thoughts, ask questions, or provide additional information in the comments section below each curiosity. Engage in thoughtful discussions with fellow enthusiasts.
*   **Follow Users:** Found someone whose submissions consistently pique your interest? Visit their profile and click "Follow" to see their new curiosities directly in your personalized feed.
*   **Share:** Use the integrated share buttons to spread the wonder of CurioSphere to your social media networks.

## Running Tests

CurioSphere prides itself on a robust testing suite. To ensure everything is working as expected, you can run the tests using RSpec:

```bash
bundle exec rspec
```

This command will execute all unit, integration, and feature tests located in the `spec/` directory. For specific tests, you can target a file or directory:

```bash
bundle exec rspec spec/models/curiosity_spec.rb
bundle exec rspec spec/features/user_authentication_spec.rb
```

We aim for high test coverage, and all new features and bug fixes should be accompanied by appropriate tests.

## Database Schema Overview

CurioSphere's data model is designed to be flexible and extensible, supporting a rich network of interconnected information. Here's a high-level overview of our primary models and their relationships:

*   **`User`**:
    *   Manages user authentication, profiles, submitted curiosities, and interactions.
    *   `has_many :curiosities`, `has_many :comments`, `has_many :likes`, `has_many :follower_relationships`, `has_many :following_relationships`.
*   **`Curiosity`**:
    *   Represents a unique item, fact, or discovery submitted by a user.
    *   `belongs_to :user`, `has_many :comments`, `has_many :likes`, `has_many :taggings`, `has_many :tags` through `taggings`, `has_many :curiosity_categories`, `has_many :categories` through `curiosity_categories`.
    *   Uses Active Storage for image attachments.
*   **`Category`**:
    *   Defines broad thematic classifications for curiosities (e.g., "Biology," "History," "Technology," "Art").
    *   `has_many :curiosity_categories`, `has_many :curiosities` through `curiosity_categories`.
*   **`Tag`**:
    *   User-generated keywords that provide granular descriptive metadata for curiosities.
    *   `has_many :taggings`, `has_many :curiosities` through `taggings`.
*   **`Comment`**:
    *   Allows users to post textual discussions on a `Curiosity`.
    *   `belongs_to :user`, `belongs_to :curiosity`.
*   **`Like`**:
    *   Records a user's appreciation for a `Curiosity` or `Comment` (polymorphic association).
    *   `belongs_to :user`, `belongs_to :likeable, polymorphic: true`.
*   **`Follow`**:
    *   Manages user-to-user following relationships (e.g., User A follows User B).
    *   `belongs_to :follower, class_name: 'User'`, `belongs_to :followed, class_name: 'User'`.
*   **`CuriosityCategory` (Join Table)**:
    *   `belongs_to :curiosity`, `belongs_to :category`.
*   **`Tagging` (Join Table)**:
    *   `belongs_to :curiosity`, `belongs_to :tag`.

This structure allows for a flexible and rich categorization, tagging, and interaction model, supporting the diverse nature of "curiosities" on our platform.

## Deployment

CurioSphere is designed for easy deployment to cloud platforms. While specific instructions may vary, here's a general guide for deploying to Heroku as an example:

1.  **Create a Heroku App:**
    ```bash
    heroku create curiosphere-wtb34o2-prod --buildpack heroku/ruby
    ```
2.  **Add PostgreSQL Add-on:**
    ```bash
    heroku addons:create heroku-postgresql:hobby-dev
    ```
3.  **Set Up Active Storage:** Configure your `config/storage.yml` for production (e.g., using S3) and set the necessary environment variables (e.g., `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`, `AWS_BUCKET_NAME`) on Heroku.
    ```bash
    heroku config:set AWS_ACCESS_KEY_ID=xxx AWS_SECRET_ACCESS_KEY=yyy AWS_REGION=zzz AWS_BUCKET_NAME=your-curio-bucket
    ```
4.  **Set Rails Master Key:**
    ```bash
    heroku config:set RAILS_MASTER_KEY=$(cat config/master.key)
    ```
5.  **Set Environment Variables for Mailer/Other Services:**
    ```bash
    heroku config:set MAILER_SENDER="no-reply@curiosphere.com"
    ```
6.  **Push to Heroku:**
    ```bash
    git push heroku main
    ```
7.  **Run Migrations:**
    ```bash
    heroku run rails db:migrate
    ```
8.  **Seed Database (Optional):**
    ```bash
    heroku run rails db:seed
    ```
9.  **Scale Web & Worker Dynos (if using Sidekiq):**
    ```bash
    heroku ps:scale web=1 worker=1
    ```
    Ensure your `Procfile` is correctly configured for both `web` (Rails server) and `worker` (Sidekiq).

```
# Procfile example
web: bundle exec puma -C config/puma.rb
worker: bundle exec sidekiq -c 2 -q default -q mailers
```

For other platforms like AWS or DigitalOcean, similar steps involving environment configuration, database setup, and web server/application server (e.g., Nginx + Puma) orchestration would apply.

## Future Enhancements & Roadmap

CurioSphere is an evolving platform, and we have an exciting roadmap of features planned to enhance the user experience and expand its capabilities:

*   **User-Generated Collections/Boards:** Allow users to curate and organize their favorite curiosities into public or private collections, similar to Pinterest boards.
*   **Advanced User Profiles:**
    *   Detailed statistics on contributions, likes received, and community engagement.
    *   Customizable profile banners and themes.
    *   Integration with external APIs for displaying related interests.
*   **Direct Messaging System:** Enable private communication between users to facilitate discussions, collaborations, and knowledge exchange.
*   **Geotagging for Curiosities:** For physical items or phenomena, allow users to optionally add location data, opening up geographical exploration.
*   **Video & Audio Embeds:** Support embedding rich media content (YouTube, Vimeo, SoundCloud) to enhance curiosity descriptions.
*   **Moderation Tools & Reporting System:** Robust tools for the community and administrators to report inappropriate content, ensuring a safe and positive environment.
*   **Personalized Recommendation Engine:** Implement algorithms to suggest curiosities and users based on browsing history, likes, and follows.
*   **Multi-language Support (Internationalization):** Expand CurioSphere's reach to a global audience by supporting multiple languages.
*   **API for Developers:** A public API to allow third-party developers to build applications and integrations with CurioSphere data.
*   **Progressive Web App (PWA) / Mobile App:** Enhance accessibility and user experience on mobile devices with PWA features or dedicated native applications.
*   **Dark Mode:** An eagerly requested feature for a more comfortable viewing experience in low-light conditions.
*   **Gamification Elements:** Badges, points, and leaderboards to encourage participation and contributions.

We are continuously listening to community feedback and iterating on the platform to make CurioSphere the ultimate destination for curiosity seekers.

## Contributing

We wholeheartedly welcome contributions from the community! Whether you're a seasoned Rails developer, a budding frontend enthusiast, a technical writer, or simply passionate about curiosities, your input is invaluable.

Please read our `CONTRIBUTING.md` for full details on our contribution process.

### Reporting Issues

Found a bug? Have a suggestion for improvement? Please open an issue on our [GitHub Issues page](https://github.com/your_github_org/curiosphere/issues).
When reporting a bug, please include:
*   A clear and concise description of the issue.
*   Steps to reproduce the behavior.
*   Expected behavior vs. actual behavior.
*   Screenshots or error messages if applicable.
*   Your operating system and browser version.

### Feature Requests

If you have an idea for a new feature or an enhancement, please open a feature request on the [GitHub Issues page](https://github.com/your_github_org/curiosphere/issues). Describe your idea thoroughly and explain why it would be a valuable addition to CurioSphere.

### Code Contributions

1.  **Fork the Repository:** Start by forking the `curiosphere` repository to your GitHub account.
2.  **Clone Your Fork:** Clone your forked repository to your local machine:
    ```bash
    git clone https://github.com/YOUR_USERNAME/curiosphere.git
    cd curiosphere
    ```
3.  **Create a New Branch:** Create a new branch for your feature or bug fix:
    ```bash
    git checkout -b feature/your-feature-name-or-bugfix/issue-number
    ```
4.  **Make Your Changes:** Implement your changes, ensuring to follow our code style guidelines (enforced by RuboCop). Write tests for new features or bug fixes.
5.  **Run Tests:** Before committing, ensure all tests pass:
    ```bash
    bundle exec rspec
    ```
6.  **Commit Your Changes:** Write clear, concise commit messages.
    ```bash
    git commit -m "feat: Add new advanced search functionality"
    ```
7.  **Push to Your Fork:**
    ```bash
    git push origin feature/your-feature-name-or-bugfix/issue-number
    ```
8.  **Open a Pull Request:** Go to the original `curiosphere` repository on GitHub and open a new Pull Request from your branch.
    *   Provide a descriptive title and detailed description of your changes.
    *   Reference any relevant issues (e.g., `Closes #123`).
    *   Ensure all checks pass.

Our team will review your pull request, provide feedback, and work with you to merge it into the main codebase.

### Code of Conduct

Please note that this project is released with a [Contributor Code of Conduct](CODE_OF_CONDUCT.md). By participating in this project, you agree to abide by its terms. We strive to create an inclusive and welcoming environment for everyone.

## Meet the Team

CurioSphere - WTB34O2 is brought to you by a passionate team of developers and designers.

*   **[John Doe](https://github.com/johndoe)** - Lead Developer, Backend Architect
*   **[Jane Smith](https://github.com/janesmith)** - Frontend Specialist, UX/UI Designer
*   **[Alice Johnson](https://github.com/alicej)** - Database Admin, Testing & Quality Assurance
*   **[Bob Williams](https://github.com/bobw)** - DevOps & Deployment Specialist

(Replace with actual team members and GitHub profiles)

## License

This project is licensed under the MIT License - see the [LICENSE.md](LICENSE.md) file for details.

```
MIT License

Copyright (c) [YYYY] [Your Name or Organization]

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Acknowledgements

*   **Ruby on Rails Core Team:** For creating and maintaining such an incredible framework.
*   **Open Source Community:** For the countless gems, libraries, and tools that make modern web development a joy.
*   **[Your Specific Inspirations/Mentors]:** (e.g., "Inspired by the curious minds on Reddit's r/interestingasfuck and r/oddities.")
*   **Contributors:** A huge thank you to everyone who has contributed code, reported bugs, or suggested improvements.

## Support & Contact

If you have any questions, need assistance, or just want to chat about CurioSphere, feel free to reach out!

*   **GitHub Issues:** For bugs and feature requests, please use our [GitHub Issues page](https://github.com/your_github_org/curiosphere/issues).
*   **Email:** You can reach the core team directly at [support@curiosphere.com](mailto:support@curiosphere.com).
*   **Twitter:** Follow us on Twitter for updates and announcements: [@CurioSphereApp](https://twitter.com/CurioSphereApp) (Replace with actual contact info).

Thank you for exploring CurioSphere - WTB34O2. We hope you find it as wonderfully weird and endlessly fascinating as we do!