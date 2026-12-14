
# MongoDB Installation

As part of my full stack development journey, I started setting up MongoDB on my system.

MongoDB is a database that helps us store and manage application data. I'll be using it later while learning backend development with Node.js and Express.js.

## Steps I followed

### 1. Opened the MongoDB website

Visited the official MongoDB Community Server download page:

https://www.mongodb.com/try/download/community

### 2. Selected the download options

On the download page, I selected the following options for my Windows system:

- Version: Latest stable version
- Platform: Windows x64
- Package: MSI

### 3. Downloaded MongoDB

After selecting the required options, I clicked the Download button and downloaded the MongoDB Community Server installer.

### 4. Installed MongoDB

Once the download was complete:

- Opened the downloaded `.msi` file.
- Clicked **Next**.
- Accepted the license agreement.
- Selected the Complete installation option.
- Kept the default installation settings.
- Selected the option to install MongoDB as a Windows Service.
- Continued with the installation.
- Clicked **Install** and waited for it to finish.
- Clicked **Finish**.

### 5. Installed MongoDB Compass

During installation, I also selected MongoDB Compass if the option was available.

MongoDB Compass is a graphical user interface (GUI) that helps us view and manage databases without writing every command manually.

It allows us to:

- View databases and collections.
- Insert and view documents.
- Run queries.
- Manage database information.

### 6. Verified the installation

After installation, I opened the Command Prompt or VS Code terminal and executed:

To check the MongoDB server version:

```bash
mongod --version
```

To check the MongoDB Shell version:

```bash
mongosh --version
```

If the commands display version numbers, the corresponding components are installed and available in the terminal.

**Note:** MongoDB Server (`mongod`) and MongoDB Shell (`mongosh`) are separate components. If `mongosh` is not recognized, it may need to be installed separately.

### 7. Connected to MongoDB

After installing MongoDB Server and MongoDB Shell, I opened the terminal and executed:

```bash
mongosh
```

This connects to the MongoDB server running locally using the default connection settings.

The default local connection address is:

```text
mongodb://localhost:27017
```

If the connection is successful, I can start interacting with MongoDB through the shell.

## What I learned

- MongoDB is a NoSQL document database.
- MongoDB stores data in documents.
- Documents are organized into collections.
- Collections are grouped inside databases.
- MongoDB Compass provides a graphical interface to manage databases.
- `mongod` is the MongoDB database server.
- `mongosh` is the MongoDB Shell used to interact with the database.

## Next Step

Now that MongoDB is installed, I'll start learning its basics, understand databases, collections and documents, and practice performing CRUD operations.

**One more step forward in my full stack development journey!**
