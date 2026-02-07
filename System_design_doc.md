# Frontend System Design Document
## Docu-Man - Document Management System

**Version:** 2.0  
**Role:** Senior Frontend Engineer  
**Last Updated:** February 2026

---

## 1. Architectural Overview

### High-Level Architecture

```
┌─────────────────────────────────────────────────────┐
│                   User Interface                    │
│              (React Components + Bootstrap)         │
└──────────────────┬──────────────────────────────────┘
                   │
┌──────────────────▼──────────────────────────────────┐
│              Application State Layer                │
│         (Context API + Custom Hooks)                │
│  - AuthContext (Token, User Session)                │
│  - ToastContext (Notifications)                     │
│  - DocumentContext (Document State)                 │
└──────────────────┬──────────────────────────────────┘
                   │
┌──────────────────▼──────────────────────────────────┐
│              Service Layer (API)                    │
│           (Axios Instance + Interceptors)           │
│  - authService.js                                   │
│  - documentService.js                               │
│  - apiClient.js (Axios config)                      │
└──────────────────┬──────────────────────────────────┘
                   │
┌──────────────────▼──────────────────────────────────┐
│              Backend REST APIs                      │
│               (.NET + MySQL)                        │
│  - /generateOTP                                     │
│  - /validateOTP                                     │
│  - /saveDocumentEntry                               │
│  - /searchDocumentEntry                             │
│  - /documentTags                                    │
│  - /downloadDocument                                │
└─────────────────────────────────────────────────────┘
```

---

## 2. Design Patterns & Principles

### 2.1 Container-Presentational Pattern

**Rationale:** Separation of business logic from presentation logic

**Implementation:**

**Containers (Pages):**
- Located in `src/pages/`
- Handle data fetching
- Manage local state
- Handle side effects
- Pass data to presentational components

Example:
```javascript
// src/pages/UploadDocument.jsx
function UploadDocumentPage() {
  const [formData, setFormData] = useState({});
  const [loading, setLoading] = useState(false);
  
  const handleSubmit = async () => {
    // Business logic here
  };
  
  return <UploadDocumentForm onSubmit={handleSubmit} />;
}
```

**Presentational Components:**
- Located in `src/components/`
- Pure UI components
- Receive data via props
- Emit events via callbacks
- No API calls or complex logic

Example:
```javascript
// src/components/forms/UploadDocumentForm.jsx
function UploadDocumentForm({ onSubmit, loading }) {
  return (
    <form onSubmit={onSubmit}>
      {/* UI elements */}
    </form>
  );
}
```

---

### 2.2 Service Layer Pattern

**Rationale:** Centralize API logic for reusability and maintainability

**Structure:**
```
src/services/
├── apiClient.js       # Axios instance configuration
├── authService.js     # Authentication APIs
├── documentService.js # Document-related APIs
└── interceptors.js    # Request/response interceptors
```

**Benefits:**
- Single source of truth for API calls
- Easy to mock for testing
- Centralized error handling
- Token injection in one place

**Example:**
```javascript
// src/services/authService.js
export const authService = {
  async generateOTP(mobile) {
    const response = await apiClient.post('/generateOTP', { mobile });
    return response.data;
  },
  
  async validateOTP(mobile, otp) {
    const response = await apiClient.post('/validateOTP', { mobile, otp });
    return response.data;
  }
};
```

---

### 2.3 Context Pattern for State Management

**Rationale:** Share global state without prop drilling

**Contexts:**

1. **AuthContext**
   - User token
   - Authentication status
   - Login/logout functions
   - User information

2. **ToastContext**
   - Toast notifications
   - Success/error messages
   - Auto-dismiss logic

3. **DocumentContext (Optional)**
   - Recently uploaded documents
   - Search filters state
   - Tag cache

**Example:**
```javascript
// src/context/AuthContext.jsx
export const AuthContext = createContext();

export function AuthProvider({ children }) {
  const [token, setToken] = useState(localStorage.getItem('token'));
  const [user, setUser] = useState(null);
  
  const login = (newToken) => {
    setToken(newToken);
    localStorage.setItem('token', newToken);
  };
  
  const logout = () => {
    setToken(null);
    localStorage.removeItem('token');
  };
  
  return (
    <AuthContext.Provider value={{ token, user, login, logout }}>
      {children}
    </AuthContext.Provider>
  );
}
```

---

### 2.4 Custom Hooks Pattern

**Rationale:** Reusable stateful logic

**Common Hooks:**

1. **useAuth** - Access authentication context
2. **useToast** - Show toast notifications
3. **useApi** - Generic API call hook with loading/error states
4. **useForm** - Form state management and validation
5. **useDebounce** - Debounced values for search

**Example:**
```javascript
// src/hooks/useApi.js
export function useApi(apiFunction) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);
  
  const execute = async (...args) => {
    setLoading(true);
    setError(null);
    try {
      const result = await apiFunction(...args);
      setData(result);
      return result;
    } catch (err) {
      setError(err);
      throw err;
    } finally {
      setLoading(false);
    }
  };
  
  return { data, loading, error, execute };
}
```

---

## 3. Application Flow Diagrams

### 3.1 Authentication Flow

```
User Opens App
    ↓
Check for token in localStorage
    ↓
    ├─ Token exists & valid? → Redirect to Dashboard
    ↓
    └─ No token → Show Login Page
    
Login Page
    ↓
User enters mobile number
    ↓
Click "Send OTP"
    ↓
API: /generateOTP
    ↓
Success: Show OTP input screen
    ↓
User enters OTP
    ↓
Click "Verify"
    ↓
API: /validateOTP
    ↓
Success: Receive token
    ↓
Store token (localStorage + Context)
    ↓
Redirect to Dashboard
```

---

### 3.2 Document Upload Flow

```
User navigates to Upload Page
    ↓
Page loads with empty form
    ↓
Fetch existing tags: GET /documentTags
    ↓
User fills form fields
    │
    ├─ Select Category (Personal/Professional)
    │   ↓
    │   Sub-category dropdown updates dynamically
    │
    ├─ Enter date (date picker)
    │
    ├─ Add tags (autocomplete from fetched tags)
    │
    ├─ Enter remarks (optional)
    │
    └─ Upload file (PDF/Image)
        ↓
        Validate file type
        ↓
        Show preview/file info
    ↓
User clicks "Upload Document"
    ↓
Validate all required fields
    ↓
Show loading state
    ↓
API: POST /saveDocumentEntry (multipart/form-data)
    ↓
    ├─ Success
    │   ↓
    │   Show success toast
    │   ↓
    │   Clear form
    │   ↓
    │   Option to upload another
    │
    └─ Error
        ↓
        Show error toast
        ↓
        Keep form data
```

---

### 3.3 Document Search Flow

```
User navigates to Search Page
    ↓
Page loads with filter inputs + empty results
    ↓
User sets filters (all optional):
    ├─ Category
    ├─ Sub-category
    ├─ Tags
    ├─ From Date
    └─ To Date
    ↓
User clicks "Search" (or presses Enter)
    ↓
Show loading state
    ↓
API: POST /searchDocumentEntry
    ↓
    ├─ Results found
    │   ↓
    │   Display results (Table/Cards)
    │   ↓
    │   Show result count
    │   ↓
    │   Enable pagination if needed
    │
    └─ No results
        ↓
        Show empty state message
```

---

### 3.4 Document Preview & Download Flow

```
User clicks "Preview" on a document
    ↓
Open preview modal
    ↓
Check file type
    ↓
    ├─ PDF
    │   ↓
    │   Load PDF viewer (iframe or PDF.js)
    │
    ├─ Image
    │   ↓
    │   Display image with zoom controls
    │
    └─ Other
        ↓
        Show "Preview not available" message
    ↓
Display document metadata
    ↓
User clicks "Download"
    ↓
API: GET /downloadDocument/{id}
    ↓
Browser initiates file download
    ↓
Show success toast
```

---

## 4. Component Architecture

### 4.1 Component Hierarchy

```
App.jsx
│
├─ Providers (Wrap entire app)
│   ├─ AuthProvider
│   ├─ ToastProvider
│   └─ Router
│
├─ Layout Components
│   ├─ Navbar
│   ├─ Sidebar
│   └─ Footer (optional)
│
└─ Routes
    ├─ Public Routes (No Auth Required)
    │   └─ Login Page
    │
    └─ Protected Routes (Auth Required)
        ├─ Dashboard Page
        ├─ Upload Document Page
        ├─ Search Documents Page
        └─ Admin Page (User Creation)
```

---

### 4.2 Component Structure

**Page Components** (`src/pages/`)
- LoginPage.jsx
- Dashboard.jsx
- UploadDocument.jsx
- SearchDocuments.jsx
- AdminPage.jsx

**Layout Components** (`src/components/layout/`)
- Navbar.jsx
- Sidebar.jsx
- PageHeader.jsx
- Footer.jsx

**Form Components** (`src/components/forms/`)
- OTPForm.jsx
- UploadDocumentForm.jsx
- SearchFilters.jsx
- UserCreationForm.jsx

**UI Components** (`src/components/ui/`)
- Button.jsx
- Input.jsx
- Select.jsx
- DatePicker.jsx
- TagInput.jsx
- FileUpload.jsx
- Modal.jsx
- Toast.jsx
- Card.jsx
- Table.jsx
- Spinner.jsx

**Feature Components** (`src/components/features/`)
- DocumentCard.jsx
- DocumentTable.jsx
- DocumentPreviewModal.jsx
- TagChip.jsx

---

### 4.3 Component Communication

**Parent → Child:**
- Props

**Child → Parent:**
- Callback functions via props

**Sibling Components:**
- Lift state to common parent
- Use Context for global state

**Deep Components:**
- Context API

---

## 5. State Management Strategy

### 5.1 Local State (useState)
**Use for:**
- Form input values
- UI state (modals open/closed)
- Component-specific data

**Example:**
```javascript
const [formData, setFormData] = useState({
  category: '',
  subCategory: '',
  tags: []
});
```

---

### 5.2 Global State (Context API)

**AuthContext State:**
```javascript
{
  token: string | null,
  user: object | null,
  isAuthenticated: boolean,
  login: (token) => void,
  logout: () => void
}
```

**ToastContext State:**
```javascript
{
  toasts: Array<{id, type, message}>,
  showToast: (type, message) => void,
  removeToast: (id) => void
}
```

---

### 5.3 Server State (API Data)
**Managed by:**
- Custom hooks (useApi)
- React Query or SWR (optional enhancement)

**Pattern:**
```javascript
const { data, loading, error, execute } = useApi(documentService.search);

useEffect(() => {
  execute(filters);
}, [filters]);
```

---

## 6. Routing Architecture

### 6.1 Route Configuration

```javascript
// src/routes/index.jsx
const routes = [
  {
    path: '/',
    element: <ProtectedRoute><Dashboard /></ProtectedRoute>
  },
  {
    path: '/login',
    element: <LoginPage />
  },
  {
    path: '/upload',
    element: <ProtectedRoute><UploadDocument /></ProtectedRoute>
  },
  {
    path: '/search',
    element: <ProtectedRoute><SearchDocuments /></ProtectedRoute>
  },
  {
    path: '/admin',
    element: <ProtectedRoute><AdminPage /></ProtectedRoute>
  }
];
```

---

### 6.2 Protected Route Component

```javascript
// src/components/ProtectedRoute.jsx
function ProtectedRoute({ children }) {
  const { isAuthenticated } = useAuth();
  const navigate = useNavigate();
  
  useEffect(() => {
    if (!isAuthenticated) {
      navigate('/login');
    }
  }, [isAuthenticated]);
  
  return isAuthenticated ? children : null;
}
```

---

## 7. API Integration Layer

### 7.1 Axios Configuration

```javascript
// src/services/apiClient.js
import axios from 'axios';

const apiClient = axios.create({
  baseURL: process.env.VITE_API_BASE_URL || 'https://api.example.com',
  headers: {
    'Content-Type': 'application/json'
  },
  timeout: 30000 // 30 seconds
});

export default apiClient;
```

---

### 7.2 Request Interceptor (Token Injection)

```javascript
// src/services/interceptors.js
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
```

---

### 7.3 Response Interceptor (Error Handling)

```javascript
apiClient.interceptors.response.use(
  (response) => {
    return response;
  },
  (error) => {
    if (error.response?.status === 401) {
      // Unauthorized - clear token and redirect to login
      localStorage.removeItem('token');
      window.location.href = '/login';
    }
    
    // Centralized error formatting
    const errorMessage = error.response?.data?.message 
      || error.message 
      || 'An error occurred';
    
    return Promise.reject(new Error(errorMessage));
  }
);
```

---

### 7.4 Service Layer Structure

**authService.js**
```javascript
export const authService = {
  generateOTP: (mobile) => apiClient.post('/generateOTP', { mobile }),
  validateOTP: (mobile, otp) => apiClient.post('/validateOTP', { mobile, otp })
};
```

**documentService.js**
```javascript
export const documentService = {
  getTags: () => apiClient.get('/documentTags'),
  
  uploadDocument: (formData) => {
    return apiClient.post('/saveDocumentEntry', formData, {
      headers: { 'Content-Type': 'multipart/form-data' }
    });
  },
  
  searchDocuments: (filters) => 
    apiClient.post('/searchDocumentEntry', filters),
  
  downloadDocument: (id) => 
    apiClient.get(`/downloadDocument/${id}`, { responseType: 'blob' }),
  
  downloadMultipleAsZip: (documentIds) => 
    apiClient.post('/downloadDocumentsZIP', { documentIds }, { responseType: 'blob' })
};
```

---

## 8. Error Handling Strategy

### 8.1 Error Categories

**1. Network Errors:**
- No internet connection
- Request timeout
- Server unreachable

**2. Authentication Errors:**
- Invalid token
- Expired token
- Unauthorized access

**3. Validation Errors:**
- Invalid input format
- Missing required fields
- File type not allowed

**4. Server Errors:**
- 500 Internal Server Error
- Database errors
- Business logic errors

---

### 8.2 Error Handling Flow

```
API Call
    ↓
Try-Catch Block
    ↓
    ├─ Success
    │   ↓
    │   Return data
    │
    └─ Error
        ↓
        Check error type
        ↓
        ├─ Network Error
        │   → Show "Check your connection"
        │
        ├─ 401 Unauthorized
        │   → Clear token
        │   → Redirect to login
        │
        ├─ 400 Bad Request
        │   → Show validation errors
        │
        └─ Other Errors
            → Show generic error message
```

---

### 8.3 Error Display Methods

**1. Toast Notifications** (for general errors)
```javascript
showToast('error', 'Failed to upload document');
```

**2. Inline Field Errors** (for form validation)
```javascript
<Input error={errors.mobile} />
```

**3. Error Boundary** (for React component errors)
```javascript
<ErrorBoundary fallback={<ErrorPage />}>
  <App />
</ErrorBoundary>
```

---

## 9. Performance Optimization

### 9.1 Code Splitting (Lazy Loading)

```javascript
const Dashboard = lazy(() => import('./pages/Dashboard'));
const UploadDocument = lazy(() => import('./pages/UploadDocument'));
const SearchDocuments = lazy(() => import('./pages/SearchDocuments'));

function App() {
  return (
    <Suspense fallback={<Spinner />}>
      <Routes>
        <Route path="/" element={<Dashboard />} />
        {/* other routes */}
      </Routes>
    </Suspense>
  );
}
```

---

### 9.2 Memoization

**React.memo** (for expensive components)
```javascript
export default React.memo(DocumentCard);
```

**useMemo** (for expensive calculations)
```javascript
const filteredDocuments = useMemo(() => {
  return documents.filter(doc => doc.category === selectedCategory);
}, [documents, selectedCategory]);
```

**useCallback** (for callback functions)
```javascript
const handleSubmit = useCallback((data) => {
  // submit logic
}, [dependencies]);
```

---

### 9.3 Debouncing (Search Inputs)

```javascript
const [searchTerm, setSearchTerm] = useState('');
const debouncedSearchTerm = useDebounce(searchTerm, 500);

useEffect(() => {
  if (debouncedSearchTerm) {
    searchDocuments(debouncedSearchTerm);
  }
}, [debouncedSearchTerm]);
```

---

### 9.4 Image Optimization
- Lazy load images in search results
- Use thumbnail URLs if available
- Progressive image loading

---

### 9.5 Bundle Optimization
- Remove unused imports
- Tree shaking (Vite does this automatically)
- Minimize external dependencies
- Use production build for deployment

---

## 10. Security Considerations

### 10.1 Token Management
- Store token in localStorage (or sessionStorage for stricter security)
- Never expose token in console logs
- Clear token on logout
- Handle token expiry gracefully

### 10.2 Input Sanitization
- Validate all user inputs
- Sanitize data before display (prevent XSS)
- Use React's built-in XSS protection

### 10.3 HTTPS
- Always use HTTPS in production
- Enforce secure communication

### 10.4 Environment Variables
- Store API URLs in .env files
- Never commit .env to Git
- Different configs for dev/prod

---

## 11. Testing Strategy

### 11.1 Unit Testing
- Test individual components
- Test utility functions
- Test custom hooks
- Use Jest + React Testing Library

### 11.2 Integration Testing
- Test component interactions
- Test form submissions
- Test API service layer

### 11.3 E2E Testing (Optional)
- Test complete user flows
- Use Cypress or Playwright

---

## 12. Build & Deployment

### 12.1 Development Build
```bash
npm run dev
```
- Fast refresh
- Source maps
- Development mode

### 12.2 Production Build
```bash
npm run build
```
- Minified code
- Optimized bundle
- Production mode
- Build output in `dist/`

### 12.3 Environment Configuration

**.env.development**
```
VITE_API_BASE_URL=http://localhost:5000/api
```

**.env.production**
```
VITE_API_BASE_URL=https://api.production.com
```

---

## 13. Folder Structure (Final)

```
docu-man/
├── public/
│   └── favicon.ico
│
├── src/
│   ├── assets/
│   │   ├── images/
│   │   └── icons/
│   │
│   ├── components/
│   │   ├── layout/
│   │   │   ├── Navbar.jsx
│   │   │   ├── Sidebar.jsx
│   │   │   └── Footer.jsx
│   │   │
│   │   ├── forms/
│   │   │   ├── OTPForm.jsx
│   │   │   ├── UploadDocumentForm.jsx
│   │   │   └── SearchFilters.jsx
│   │   │
│   │   ├── ui/
│   │   │   ├── Button.jsx
│   │   │   ├── Input.jsx
│   │   │   ├── Modal.jsx
│   │   │   └── Toast.jsx
│   │   │
│   │   └── features/
│   │       ├── DocumentCard.jsx
│   │       ├── DocumentTable.jsx
│   │       └── DocumentPreviewModal.jsx
│   │
│   ├── pages/
│   │   ├── LoginPage.jsx
│   │   ├── Dashboard.jsx
│   │   ├── UploadDocument.jsx
│   │   ├── SearchDocuments.jsx
│   │   └── AdminPage.jsx
│   │
│   ├── services/
│   │   ├── apiClient.js
│   │   ├── authService.js
│   │   ├── documentService.js
│   │   └── interceptors.js
│   │
│   ├── context/
│   │   ├── AuthContext.jsx
│   │   └── ToastContext.jsx
│   │
│   ├── hooks/
│   │   ├── useAuth.js
│   │   ├── useToast.js
│   │   ├── useApi.js
│   │   └── useDebounce.js
│   │
│   ├── utils/
│   │   ├── validators.js
│   │   ├── formatters.js
│   │   └── constants.js
│   │
│   ├── routes/
│   │   └── index.jsx
│   │
│   ├── styles/
│   │   └── custom.css
│   │
│   ├── App.jsx
│   └── main.jsx
│
├── .env.development
├── .env.production
├── .gitignore
├── package.json
├── vite.config.js
└── README.md
```

---

## 14. Design Decisions Log

| Decision | Rationale | Alternatives Considered |
|----------|-----------|------------------------|
| React + Vite | Fast dev experience, modern tooling | Create React App |
| Context API | Built-in, no extra deps | Redux, Zustand |
| Bootstrap | Quick UI development | Tailwind, Material-UI |
| Axios | Interceptors, better error handling | Fetch API |
| localStorage | Persist token across sessions | sessionStorage |

---

**End of System Design Document**
