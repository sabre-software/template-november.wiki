

---

#### **Objective**  
This exercise reinforces the concepts of branching, making changes, and creating pull requests. Each mentee will independently perform a small task to simulate collaboration and practice Git workflows.

---

### **Scenario**  
You are part of a team enhancing a website. The task is to add your personal touch by updating the `index.html` file with a new list item linking to an external webpage of your choice.

---

### **Instructions**

#### **1. Fork and Clone the Repository**
1. Fork the shared repository to your GitHub account.
2. Clone your forked repository to your local machine:
   ```bash
   git clone <your_forked_repository_url>
   cd pull-requests-exercise
   ```

#### **2. Create a Feature Branch**
- Create a new branch to work on your changes:
  ```bash
  git checkout -b feature-add-my-link
  ```

#### **3. Modify the `index.html` File**
- Open `index.html` in a text editor.
- Add a new list item under the existing links. For example:
  ```html
  <li><a href="https://www.example.com" target="_blank">Visit My Favorite Site</a></li>
  ```

#### **4. Commit Your Changes**
- Stage and commit your changes with a clear message:
  ```bash
  git add index.html
  git commit -m "Add a link to my favorite site"
  ```

#### **5. Push Your Changes**
- Push your feature branch to your forked repository:
  ```bash
  git push origin feature-add-my-link
  ```

#### **6. Open a Pull Request**
1. Go to your forked repository on GitHub.
2. Click on **Pull Requests** > **New Pull Request**.
3. Set the base branch to `main` in the original repository and the compare branch to `feature-add-my-link` in your forked repository.
4. Add a title and description for your pull request (e.g., "Add my favorite site link to index.html").
5. Submit the pull request.

---

### **Completion Steps**
1. Ensure your pull request is visible in the shared repository.
2. Tag the mentor or reviewer for approval.
3. Wait for feedback or approval.

---

### **Expected Output**
By the end of this exercise:
- You will have created a branch, made changes, and submitted a pull request.
- Your contribution will be reviewed and merged into the shared repository.

---

### **Best Practices**
- Write meaningful commit messages (e.g., "Add link to my favorite site" instead of "Made changes").
- Test your changes locally before committing.
- Follow the branching and naming conventions from class.