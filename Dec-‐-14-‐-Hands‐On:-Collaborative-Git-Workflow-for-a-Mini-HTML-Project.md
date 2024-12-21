#### **Scenario**  
Developers A and B will collaborate on creating a simple HTML webpage using basic Git commands. The project will involve creating and merging branches and simulating a release workflow.

---

### **Exercise Steps**

#### **1. Initial Setup**  
1. **Set up a shared repository:**  
   - Developer A creates a GitHub repository named `mini-html-project`.  
   - Developer A adds Developer B as a collaborator.  
   
2. **Clone the repository:**  
   - Both developers clone the repository locally using:  
     ```bash
     git clone <repository_url>
     ```

3. **Create the initial project structure:**  
   - Developer A adds an `index.html` file with basic boilerplate:  
     ```html
     <!DOCTYPE html>
     <html>
     <head>
         <title>Mini Project</title>
     </head>
     <body>
         <h1>Welcome to the Mini Project</h1>
     </body>
     </html>
     ```  
   - Developer A commits and pushes this to the `main` branch:  
     ```bash
     git add index.html
     git commit -m "Add initial HTML structure"
     git push origin main
     ```

---

#### **2. Feature Branch Workflow**  
1. **Create a feature branch:**  
   - Developer B creates a new branch `feature-add-paragraph`:  
     ```bash
     git checkout -b feature-add-paragraph
     ```  
   - Developer B adds a paragraph to `index.html` and commits:  
     ```html
     <p style="color: blue;">This is a paragraph added by Developer B.</p>
     ```  
     ```bash
     git add index.html
     git commit -m "Add a blue paragraph"
     git push origin feature-add-paragraph
     ```

2. **Merge the feature branch:**  
   - Developer A reviews and merges the branch into `main`:  
     ```bash
     git checkout main
     git pull origin main
     git merge feature-add-paragraph
     git push origin main
     ```

---

#### **3. Release Workflow**  
1. **Create a release branch:**  
   - Developer A creates a `release-v1.0` branch for the first version:  
     ```bash
     git checkout -b release-v1.0
     git push origin release-v1.0
     ```  

2. **Add a footer feature branch:**  
   - Developer B creates `feature-add-footer` and adds a footer to `index.html`:  
     ```html
     <footer style="text-align: center;">Footer content by Developer B</footer>
     ```  
     ```bash
     git checkout -b feature-add-footer
     git add index.html
     git commit -m "Add footer to the page"
     git push origin feature-add-footer
     ```

3. **Add a heading style feature branch:**  
   - Developer A creates `feature-style-heading` to add inline CSS to the `<h1>`:  
     ```html
     <h1 style="color: green;">Welcome to the Mini Project</h1>
     ```  
     ```bash
     git checkout -b feature-style-heading
     git add index.html
     git commit -m "Style heading with green color"
     git push origin feature-style-heading
     ```

4. **Merge features into the release branch:**  
   - Developer A switches to the `release-v1.0` branch and merges both features:  
     ```bash
     git checkout release-v1.0
     git merge feature-add-footer
     git merge feature-style-heading
     git push origin release-v1.0
     ```

---

#### **4. Wrap-Up**  
1. **Finalize the release:**  
   - Merge the `release-v1.0` branch back into `main`:  
     ```bash
     git checkout main
     git merge release-v1.0
     git push origin main
     ```

2. **Tag the release:**  
   - Add a tag for the release:  
     ```bash
     git tag -a v1.0 -m "Version 1.0 release"
     git push origin v1.0
     ```

---

### **Key Learning Points**  
- Basic Git commands: `clone`, `checkout`, `commit`, `push`, `merge`, `tag`.  
- The purpose of branches for features and releases.  
- Collaborative workflows and resolving potential merge conflicts.