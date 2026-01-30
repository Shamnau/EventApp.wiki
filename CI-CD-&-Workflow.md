  CI/CD & Workflow

1. Branching & Pull Requests
- All changes are made in **feature branches** (e.g., `feature/mybranch`)  
- PRs are opened from feature branches to `main`  
- **Reviewer approval** is mandatory before merging  

2. GitHub Actions Workflow
- Triggered on **Pull Request** and **push to main**  
- Runs **automated tests** and Docker builds  

**********Backend Testing:** ******** 
1. Checkout code  
2. Set up Python environment (Python 3.11)  
3. Install dependencies: `pip install -r requirements.txt`  
4. Run Django tests: `python manage.py test`  

**Frontend Testing:**  
1. Set up Node.js environment (Node 18)  
2. Install dependencies: `npm ci`  
3. Run frontend tests: `node ./node_modules/jest/bin/jest.js`  

**Docker Build & Push (only on push to main):**  
1. Set up Docker Buildx  
2. Login to Docker Hub using secrets  
3. Build and push **backend image**  
4. Build and push **frontend image**  
