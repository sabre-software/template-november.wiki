#### **Objective**  
This exercise introduces pull requests as a tool for code collaboration. Developers will create new features and submit pull requests for review and approval. A reviewer will provide feedback and approve the changes.

---

### **Setup**  
- **Participants:** 3 developers (Developers A, B, C) and 1 reviewer.
- **Repository:** A shared repository named `pull-requests-exercise` is set up with an `index.html` file.

---

### **Scenario**  
The project currently has a basic `index.html` page. Developers will add new pages and links to them. The reviewer will review each pull request to ensure the changes are accurate and follow project guidelines.

---

### **Exercise Steps**

#### **1. Initial Setup (Instructor or Repository Owner)**
1. Create a repository with a basic `index.html` file:
   ```html
   <!DOCTYPE html>
   <html>
   <head>
       <title>Pull Request Exercise</title>
   </head>
   <body>
       <h1>Welcome to the Pull Request Exercise</h1>
       <ul>
           <li><a href="page1.html">Page 1</a></li>
           <li><a href="page2.html">Page 2</a></li>
           <li><a href="page3.html">Page 3</a></li>
       </ul>
   </body>
   </html>
   ```

2. Push this to the repository’s `main` branch:
   ```bash
   git init
   git add index.html
   git commit -m "Initial commit with index.html"
   git branch -M main
   git remote add origin <repository_url>
   git push -u origin main
   ```

3. Share the repository link with the students.

---

#### **2. Developer Instructions**

**Each developer will:**

1. **Clone the repository:**
   ```bash
   git clone <repository_url>
   cd pull-requests-exercise
   ```

2. **Create a feature branch:**
   - Developer A: `feature-add-page1`
   - Developer B: `feature-add-page2`
   - Developer C: `feature-add-page3`
   ```bash
   git checkout -b feature-add-pageX  # Replace X with your page number
   ```

3. **Add a new HTML page and update the link in `index.html`:**
   - Example for Developer A:
     - Create `page1.html`:
       ```html
       <!DOCTYPE html>
       <html>
       <head>
           <title>Page 1</title>
       </head>
       <body>
           <h1>Welcome to Page 1</h1>
           <p>This is the content of Page 1.</p>
       </body>
       </html>
       ```
     - Update `index.html` to link correctly:
       ```html
       <li><a href="page1.html">Page 1</a></li>
       ```

4. **Commit and push changes:**
   ```bash
   git add .
   git commit -m "Add Page X and update index.html"
   git push origin feature-add-pageX
   ```

5. **Open a pull request on GitHub:**
   - Go to the repository’s GitHub page.
   - Click **Pull Requests** > **New Pull Request**.
   - Set the base branch to `main` and the compare branch to `feature-add-pageX`.
   - Add a meaningful title and description (e.g., "Add Page 1 with updated link").
   - Assign the reviewer and submit the PR.

---

#### **3. Reviewer Instructions**

**The reviewer will:**

1. **Review the PRs:**
   - Navigate to the repository on GitHub.
   - Open each pull request.
   - Review the changes by clicking on the "Files Changed" tab.
   - Add comments or suggestions if needed.

2. **Approve or Request Changes:**
   - If the PR is satisfactory, approve it by clicking **Approve** and then **Merge Pull Request**.
   - If changes are required, add comments and request changes.

3. **Merge PRs:**
   - Once approved, merge the changes into the `main` branch.

---

#### **4. Wrap-Up**

1. **Pull Changes:**
   - After the PRs are merged, all developers pull the latest changes from the `main` branch:
     ```bash
     git checkout main
     git pull origin main
     ```

2. **Reflect and Discuss:**
   - Discuss the experience of creating and reviewing PRs.
   - Highlight the importance of clear commit messages, good documentation, and collaborative reviews.

---

### **Learning Outcomes**
- Understand the purpose and workflow of pull requests.
- Practice creating feature branches and making contributions.
- Experience code review and collaboration using GitHub PRs.

---

Let me know if you'd like additional elements or variations in this exercise!