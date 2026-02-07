# Tech Stack & Engineering Documentation
## Docu-Man - Document Management System

**Version:** 2.0  
**Role:** Senior Frontend Engineer  
**Last Updated:** February 2026

---

## 1. Technology Stack Overview

### 1.1 Core Technologies

| Layer | Technology | Version | Purpose |
|-------|-----------|---------|---------|
| **Framework** | React.js | 18.x | UI library for building components |
| **Build Tool** | Vite | 5.x | Fast development server & bundler |
| **Styling** | Bootstrap | 5.x | CSS framework for responsive design |
| **Routing** | React Router | 6.x | Client-side routing |
| **HTTP Client** | Axios | 1.x | API communication |
| **State Management** | Context API | Built-in | Global state management |
| **Version Control** | Git + GitHub | Latest | Source code management |

---

### 1.2 Development Tools

| Tool | Purpose |
|------|---------|
| **Node.js** | JavaScript runtime (v18+ required) |
| **npm** | Package manager |
| **ESLint** | Code linting |
| **Prettier** | Code formatting |
| **VS Code** | Recommended IDE |

---

### 1.3 Optional Libraries (Enhancements)

| Library | Purpose | When to Use |
|---------|---------|-------------|
| **react-datepicker** | Date picker component | If Bootstrap datepicker insufficient |
| **react-pdf** | PDF preview | For better PDF rendering |
| **react-dropzone** | File upload UI | Enhanced drag-and-drop |
| **react-hot-toast** | Toast notifications | Better toast UX |
| **date-fns** | Date formatting | Date manipulation utilities |
| **classnames** | Conditional classes | Dynamic CSS class management |

---

## 2. Project Initialization

### 2.1 Create Vite + React Project

```bash
# Create new Vite project
npm create vite@latest docu-man -- --template react

# Navigate to project
cd docu-man

# Install dependencies
npm install
```

---

### 2.2 Install Required Packages

```bash
# Core dependencies
npm install react-router-dom axios bootstrap

# Optional but recommended
npm install react-datepicker date-fns classnames

# Development dependencies
npm install --save-dev eslint prettier
```

---

### 2.3 Project Structure Setup

```bash
# Create folder structure
mkdir -p src/{components,pages,services,context,hooks,utils,routes,styles,assets}
mkdir -p src/components/{layout,forms,ui,features}
```

---

## 3. Detailed Folder Structure

```
docu-man/
│
├── public/                      # Static assets
│   ├── favicon.ico
│   └── logo.png
│
├── src/                         # Source code
│   │
│   ├── assets/                  # Images, icons, fonts
│   │   ├── images/
│   │   │   ├── logo.svg
│   │   │   └── empty-state.svg
│   │   └── icons/
│   │       ├── pdf-icon.svg
│   │       └── image-icon.svg
│   │
│   ├── components/              # Reusable components
│   │   │
│   │   ├── layout/              # Layout components
│   │   │   ├── Navbar.jsx
│   │   │   ├── Sidebar.jsx
│   │   │   ├── PageHeader.jsx
│   │   │   └── Footer.jsx
│   │   │
│   │   ├── forms/               # Form components
│   │   │   ├── OTPForm.jsx
│   │   │   ├── MobileNumberForm.jsx
│   │   │   ├── UploadDocumentForm.jsx
│   │   │   ├── SearchFilters.jsx
│   │   │   └── UserCreationForm.jsx
│   │   │
│   │   ├── ui/                  # Basic UI components
│   │   │   ├── Button.jsx
│   │   │   ├── Input.jsx
│   │   │   ├── Select.jsx
│   │   │   ├── DatePicker.jsx
│   │   │   ├── TagInput.jsx
│   │   │   ├── FileUpload.jsx
│   │   │   ├── Modal.jsx
│   │   │   ├── Toast.jsx
│   │   │   ├── Card.jsx
│   │   │   ├── Table.jsx
│   │   │   ├── Spinner.jsx
│   │   │   └── EmptyState.jsx
│   │   │
│   │   └── features/            # Feature-specific components
│   │       ├── DocumentCard.jsx
│   │       ├── DocumentTable.jsx
│   │       ├── DocumentPreviewModal.jsx
│   │       ├── TagChip.jsx
│   │       └── DownloadButton.jsx
│   │
│   ├── pages/                   # Page components (route containers)
│   │   ├── LoginPage.jsx
│   │   ├── Dashboard.jsx
│   │   ├── UploadDocument.jsx
│   │   ├── SearchDocuments.jsx
│   │   └── AdminPage.jsx
│   │
│   ├── services/                # API service layer
│   │   ├── apiClient.js         # Axios instance config
│   │   ├── authService.js       # Auth API calls
│   │   ├── documentService.js   # Document API calls
│   │   └── interceptors.js      # Request/response interceptors
│   │
│   ├── context/                 # React Context providers
│   │   ├── AuthContext.jsx      # Authentication state
│   │   ├── ToastContext.jsx     # Toast notifications
│   │   └── DocumentContext.jsx  # Document state (optional)
│   │
│   ├── hooks/                   # Custom React hooks
│   │   ├── useAuth.js           # Access auth context
│   │   ├── useToast.js          # Show toast notifications
│   │   ├── useApi.js            # Generic API hook
│   │   ├── useForm.js           # Form state management
│   │   └── useDebounce.js       # Debounced values
│   │
│   ├── utils/                   # Utility functions
│   │   ├── validators.js        # Input validation functions
│   │   ├── formatters.js        # Date, number formatting
│   │   ├── constants.js         # App constants
│   │   └── helpers.js           # Helper functions
│   │
│   ├── routes/                  # Route configuration
│   │   ├── index.jsx            # Route definitions
│   │   └── ProtectedRoute.jsx   # Auth guard component
│   │
│   ├── styles/                  # Custom styles
│   │   ├── custom.css           # Custom CSS overrides
│   │   └── variables.css        # CSS variables
│   │
│   ├── App.jsx                  # Main app component
│   ├── main.jsx                 # Entry point
│   └── index.css                # Global styles
│
├── .env.development             # Development environment vars
├── .env.production              # Production environment vars
├── .eslintrc.json               # ESLint configuration
├── .prettierrc                  # Prettier configuration
├── .gitignore                   # Git ignore rules
├── index.html                   # HTML template
├── package.json                 # Dependencies & scripts
├── vite.config.js               # Vite configuration
└── README.md                    # Project documentation
```

---

## 4. Configuration Files

### 4.1 vite.config.js

```javascript
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  server: {
    port: 3000,
    open: true
  },
  build: {
    outDir: 'dist',
    sourcemap: false
  }
});
```

---

### 4.2 .env Files

**.env.development**
```env
VITE_API_BASE_URL=http://localhost:5000/api
VITE_APP_NAME=Docu-Man
```

**.env.production**
```env
VITE_API_BASE_URL=https://api.documan.com
VITE_APP_NAME=Docu-Man
```

**Access in code:**
```javascript
const apiUrl = import.meta.env.VITE_API_BASE_URL;
```

---

### 4.3 package.json Scripts

```json
{
  "name": "docu-man",
  "version": "1.0.0",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview",
    "lint": "eslint src --ext js,jsx",
    "format": "prettier --write \"src/**/*.{js,jsx,json,css}\""
  }
}
```

---

### 4.4 .gitignore

```
# Dependencies
node_modules/
package-lock.json

# Environment variables
.env
.env.local
.env.*.local

# Build output
dist/
build/

# IDE
.vscode/
.idea/
*.swp
*.swo

# OS
.DS_Store
Thumbs.db

# Logs
logs/
*.log
npm-debug.log*
```

---

## 5. API Service Architecture

### 5.1 apiClient.js (Axios Configuration)

```javascript
import axios from 'axios';

const apiClient = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL,
  timeout: 30000,
  headers: {
    'Content-Type': 'application/json'
  }
});

export default apiClient;
```

---

### 5.2 interceptors.js (Request/Response Interceptors)

```javascript
import apiClient from './apiClient';

// Request interceptor - Add token to headers
apiClient.interceptors.request.use(
  (config) => {
    const token = localStorage.getItem('token');
    if (token) {
      config.headers['token'] = token;
    }
    return config;
  },
  (error) => {
    return Promise.reject(error);
  }
);

// Response interceptor - Handle errors globally
apiClient.interceptors.response.use(
  (response) => {
    return response;
  },
  (error) => {
    // Handle 401 Unauthorized
    if (error.response?.status === 401) {
      localStorage.removeItem('token');
      window.location.href = '/login';
    }
    
    // Format error message
    const message = error.response?.data?.message || error.message || 'An error occurred';
    return Promise.reject(new Error(message));
  }
);

export default apiClient;
```

---

### 5.3 authService.js

```javascript
import apiClient from './apiClient';

export const authService = {
  /**
   * Generate OTP for mobile number
   */
  async generateOTP(mobile) {
    const response = await apiClient.post('/generateOTP', { mobile });
    return response.data;
  },

  /**
   * Validate OTP and get auth token
   */
  async validateOTP(mobile, otp) {
    const response = await apiClient.post('/validateOTP', { mobile, otp });
    return response.data;
  }
};
```

---

### 5.4 documentService.js

```javascript
import apiClient from './apiClient';

export const documentService = {
  /**
   * Fetch all available tags
   */
  async getTags() {
    const response = await apiClient.get('/documentTags');
    return response.data;
  },

  /**
   * Upload document with metadata
   */
  async uploadDocument(formData) {
    const response = await apiClient.post('/saveDocumentEntry', formData, {
      headers: {
        'Content-Type': 'multipart/form-data'
      }
    });
    return response.data;
  },

  /**
   * Search documents with filters
   */
  async searchDocuments(filters) {
    const response = await apiClient.post('/searchDocumentEntry', filters);
    return response.data;
  },

  /**
   * Download single document
   */
  async downloadDocument(documentId) {
    const response = await apiClient.get(`/downloadDocument/${documentId}`, {
      responseType: 'blob'
    });
    return response.data;
  },

  /**
   * Download multiple documents as ZIP
   */
  async downloadMultipleAsZip(documentIds) {
    const response = await apiClient.post('/downloadDocumentsZIP', 
      { documentIds }, 
      { responseType: 'blob' }
    );
    return response.data;
  }
};
```

---

## 6. Git Workflow Strategy

### 6.1 Initial Setup

```bash
# Initialize git repository
git init

# Add remote repository
git remote add origin https://github.com/username/docu-man.git

# Create initial commit
git add .
git commit -m "chore: initialize vite react project"
git push -u origin main
```

---

### 6.2 Incremental Commit Strategy

**CRITICAL REQUIREMENT:** Code must be committed incrementally, not in bulk.

**Commit Frequency:**
- After every feature completion
- After every bug fix
- After every significant change
- Multiple times per day during development

**Bad Practice (DO NOT DO):**
```bash
# DON'T: Single commit at the end
git add .
git commit -m "complete project"
```

**Good Practice (DO THIS):**
```bash
# DO: Incremental commits
git add .
git commit -m "feat: add OTP login form UI"

# ... continue working ...
git add .
git commit -m "feat: integrate OTP generation API"

# ... continue working ...
git add .
git commit -m "feat: add OTP validation logic"
```

---

### 6.3 Commit Message Convention

Use **conventional commits** format:

```
<type>(<scope>): <subject>

Types:
- feat: New feature
- fix: Bug fix
- chore: Maintenance tasks
- docs: Documentation
- style: Code style changes (formatting)
- refactor: Code refactoring
- test: Adding tests
- perf: Performance improvements
```

**Examples:**
```bash
feat: implement OTP-based authentication
feat: add document upload form
feat: create dynamic category dropdown
feat: implement tag autocomplete
feat: add document search with filters
feat: integrate PDF preview modal
fix: resolve file upload validation issue
fix: correct date picker format bug
refactor: extract API calls to service layer
style: format code with prettier
chore: add Bootstrap CDN
chore: configure vite for production
docs: update README with setup instructions
```

---

### 6.4 Suggested Commit Timeline

**Day 1 - Morning:**
```bash
git commit -m "chore: initialize vite react project"
git commit -m "chore: install dependencies (bootstrap, axios, react-router)"
git commit -m "chore: create folder structure"
git commit -m "feat: setup routing with react-router"
git commit -m "feat: create auth context for token management"
git commit -m "feat: setup axios client with interceptors"
git commit -m "feat: create login page UI"
git commit -m "feat: add mobile number form component"
```

**Day 1 - Afternoon:**
```bash
git commit -m "feat: integrate generateOTP API"
git commit -m "feat: add OTP input form"
git commit -m "feat: implement OTP validation flow"
git commit -m "feat: add token storage and auth state"
git commit -m "feat: create protected route component"
git commit -m "feat: add logout functionality"
git commit -m "fix: handle OTP validation errors"
```

**Day 1 - Evening:**
```bash
git commit -m "feat: create dashboard layout"
git commit -m "feat: add sidebar navigation"
git commit -m "feat: create upload document page"
git commit -m "feat: add date picker component"
git commit -m "feat: implement category dropdown"
```

**Day 2 - Morning:**
```bash
git commit -m "feat: add dynamic sub-category dropdown logic"
git commit -m "feat: fetch and display existing tags"
git commit -m "feat: create tag input with autocomplete"
git commit -m "feat: add file upload with drag-drop"
git commit -m "feat: implement file type validation"
git commit -m "feat: integrate document upload API"
git commit -m "fix: resolve multipart form-data header issue"
```

**Day 2 - Afternoon:**
```bash
git commit -m "feat: create search documents page"
git commit -m "feat: add search filters component"
git commit -m "feat: implement date range filters"
git commit -m "feat: integrate search API"
git commit -m "feat: display search results in table"
git commit -m "feat: add pagination to search results"
git commit -m "feat: create document card for mobile view"
```

**Day 2 - Evening:**
```bash
git commit -m "feat: create document preview modal"
git commit -m "feat: add PDF preview functionality"
git commit -m "feat: add image preview"
git commit -m "feat: implement download single file"
git commit -m "feat: implement download multiple as ZIP"
git commit -m "feat: create admin user creation form"
git commit -m "style: apply responsive design to all pages"
git commit -m "fix: resolve mobile layout issues"
git commit -m "refactor: extract reusable components"
git commit -m "docs: update README with setup instructions"
git commit -m "chore: prepare production build"
```

---

### 6.5 Branching Strategy (Optional)

For more structured development:

```bash
# Main branch
main (or master)

# Feature branches
feature/otp-login
feature/document-upload
feature/document-search
feature/preview-modal

# Bug fix branches
fix/file-upload-validation
fix/date-picker-format
```

**Workflow:**
```bash
# Create feature branch
git checkout -b feature/otp-login

# Make commits
git commit -m "feat: add OTP login UI"
git commit -m "feat: integrate OTP API"

# Merge to main
git checkout main
git merge feature/otp-login
```

---

## 7. Code Quality Standards

### 7.1 Component Structure

**Consistent component pattern:**
```javascript
// Imports
import React, { useState, useEffect } from 'react';
import { useNavigate } from 'react-router-dom';
import { useAuth } from '../hooks/useAuth';

// Component definition
function ComponentName({ prop1, prop2 }) {
  // State
  const [state, setState] = useState(initialValue);
  
  // Hooks
  const navigate = useNavigate();
  const { token } = useAuth();
  
  // Effects
  useEffect(() => {
    // Effect logic
  }, [dependencies]);
  
  // Event handlers
  const handleEvent = () => {
    // Handler logic
  };
  
  // Render
  return (
    <div>
      {/* JSX */}
    </div>
  );
}

// PropTypes (optional)
ComponentName.propTypes = {
  prop1: PropTypes.string.isRequired,
  prop2: PropTypes.number
};

// Export
export default ComponentName;
```

---

### 7.2 Naming Conventions

| Type | Convention | Example |
|------|-----------|---------|
| **Components** | PascalCase | `DocumentCard.jsx` |
| **Functions** | camelCase | `handleSubmit()` |
| **Variables** | camelCase | `userName` |
| **Constants** | UPPER_SNAKE_CASE | `API_BASE_URL` |
| **CSS Classes** | kebab-case | `document-card` |
| **Files (non-component)** | camelCase | `authService.js` |

---

### 7.3 File Naming

```
Components: PascalCase
  ✓ Button.jsx
  ✓ DocumentCard.jsx
  
Services: camelCase
  ✓ authService.js
  ✓ documentService.js
  
Utilities: camelCase
  ✓ validators.js
  ✓ formatters.js
```

---

### 7.4 Code Formatting

**ESLint Configuration (.eslintrc.json):**
```json
{
  "extends": ["react-app"],
  "rules": {
    "no-console": "warn",
    "no-unused-vars": "warn",
    "react/prop-types": "off"
  }
}
```

**Prettier Configuration (.prettierrc):**
```json
{
  "semi": true,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "es5"
}
```

---

## 8. Testing Strategy (Optional)

### 8.1 Setup Testing

```bash
npm install --save-dev @testing-library/react @testing-library/jest-dom vitest
```

---

### 8.2 Test Structure

```javascript
// Button.test.jsx
import { render, screen, fireEvent } from '@testing-library/react';
import Button from './Button';

describe('Button Component', () => {
  it('renders button with text', () => {
    render(<Button>Click Me</Button>);
    expect(screen.getByText('Click Me')).toBeInTheDocument();
  });
  
  it('calls onClick handler when clicked', () => {
    const handleClick = vi.fn();
    render(<Button onClick={handleClick}>Click Me</Button>);
    fireEvent.click(screen.getByText('Click Me'));
    expect(handleClick).toHaveBeenCalledTimes(1);
  });
});
```

---

## 9. Performance Best Practices

### 9.1 Code Splitting

```javascript
// Lazy load pages
import { lazy, Suspense } from 'react';

const Dashboard = lazy(() => import('./pages/Dashboard'));
const UploadDocument = lazy(() => import('./pages/UploadDocument'));

function App() {
  return (
    <Suspense fallback={<Spinner />}>
      <Routes>
        <Route path="/" element={<Dashboard />} />
        <Route path="/upload" element={<UploadDocument />} />
      </Routes>
    </Suspense>
  );
}
```

---

### 9.2 Memoization

```javascript
// Memoize expensive components
export default React.memo(DocumentCard);

// Memoize expensive calculations
const sortedDocuments = useMemo(() => {
  return documents.sort((a, b) => a.date - b.date);
}, [documents]);

// Memoize callback functions
const handleSearch = useCallback((query) => {
  searchDocuments(query);
}, [searchDocuments]);
```

---

### 9.3 Image Optimization

```javascript
// Lazy load images
import { LazyLoadImage } from 'react-lazy-load-image-component';

<LazyLoadImage
  src={imageUrl}
  alt="Document"
  effect="blur"
/>
```

---

## 10. Deployment Preparation

### 10.1 Production Build

```bash
# Create optimized build
npm run build

# Test production build locally
npm run preview
```

---

### 10.2 Environment Variables

Ensure production environment variables are set:
```env
VITE_API_BASE_URL=https://api.production.com
```

---

### 10.3 Build Output

Build output in `dist/` folder:
```
dist/
├── assets/
│   ├── index-[hash].js
│   ├── index-[hash].css
│   └── [other assets]
├── index.html
└── favicon.ico
```

---

## 11. Development Workflow Summary

### Daily Development Routine

**1. Start Development Server:**
```bash
npm run dev
```

**2. Make Changes:**
- Write code for feature
- Test in browser
- Fix any issues

**3. Commit Changes:**
```bash
git add .
git commit -m "feat: descriptive message"
```

**4. Repeat:**
- Continue with next feature
- Commit after each feature/fix

**5. End of Day:**
```bash
git push origin main
```

---

## 12. Troubleshooting Guide

### Common Issues & Solutions

**Issue: Module not found**
```bash
# Solution: Install missing dependency
npm install <package-name>
```

**Issue: Port 3000 already in use**
```bash
# Solution: Change port in vite.config.js
server: { port: 3001 }
```

**Issue: API CORS error**
```bash
# Solution: Backend must enable CORS
# Or use proxy in vite.config.js
server: {
  proxy: {
    '/api': 'http://localhost:5000'
  }
}
```

**Issue: Build fails**
```bash
# Solution: Clear cache and rebuild
rm -rf node_modules dist
npm install
npm run build
```

---

## 13. Documentation Checklist

Before submission, ensure:

- [ ] README.md includes:
  - [ ] Project overview
  - [ ] Setup instructions
  - [ ] Available scripts
  - [ ] Environment variables
  - [ ] API documentation link
  - [ ] Known issues
  
- [ ] Code is well-commented
- [ ] Complex logic explained
- [ ] All commits are meaningful
- [ ] .gitignore is complete
- [ ] No sensitive data in repo

---

## 14. Submission Checklist

**Before submitting:**

- [ ] All features implemented (or partial progress documented)
- [ ] Code is committed incrementally (not in bulk)
- [ ] Commit messages are meaningful
- [ ] README.md is complete
- [ ] Application runs without errors
- [ ] Production build succeeds
- [ ] GitHub repository is accessible
- [ ] No API keys or secrets in code
- [ ] .env files are gitignored

---

**End of Tech Stack Documentation**
