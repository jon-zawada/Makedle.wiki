# Getting Started

Welcome to **Makedle**! This guide will help you set up and run the project on your local machine.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Installation](#installation)
3. [Running the Application](#running-the-application)
4. [Testing](#testing)

---

## Prerequisites

Before setting up the project, make sure you have the following installed:

- **Node.js**: v14.0.0 or higher  
  [Install Node.js](https://nodejs.org/en/download/package-manager) (recommended: v18.14.2 or later)

- **PostgreSQL**: v14.0 or higher  
  [Install PostgreSQL](https://www.postgresql.org/download/)
  -Recommended homebrew installation of postgres on Mac
  ```sh
  brew install postgresql
  ```

### Installation

1. Clone the repo
   ```sh
   git clone https://github.com/github_username/repo_name.git
   ```
2. Navigate to server
   ```sh
   cd server
3. Install NPM packages
   ```sh
   npm install
   ```
4. Copy the contents of .env.example into an .env and fill in values for `DB_USER`, `DB_PASSWORD`, `DB_PORT`
   ```sh
   cp .env.example .env
   ```
5. Create database
   ```sh
   npm run seed-db
   ```

## Running the Application

1. Run server
   ```sh
   npm run dev
   ```
## Testing

