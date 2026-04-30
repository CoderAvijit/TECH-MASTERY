# React

---

## 1. React Fundamentals

### 📖 Definition
React is a JavaScript library for building user interfaces using a component-based model. Components are reusable, composable functions that receive data (`props`) and return JSX (a syntax extension for describing UI). React efficiently updates the DOM by comparing virtual DOM trees (reconciliation).

### 💡 Why it exists
Traditional DOM manipulation is imperative — you explicitly tell the browser what to change. React is declarative — you describe what the UI should look like for given state, and React figures out how to efficiently update the DOM to match. This eliminates a whole class of bugs from manual DOM synchronization.

### 🌍 Real-world analogy
React is like a smart spreadsheet: you define formulas (components describing UI based on data), and when data changes, the spreadsheet automatically recalculates and updates the affected cells. You never manually write "erase cell B5 and write the new value" — the spreadsheet figures it out.

### 🔍 Deep explanation
**React's key concepts:**
- **Component** — a function that takes props and returns JSX
- **JSX** — HTML-like syntax compiled to `React.createElement()` calls
- **State** — component-local data that triggers re-render when changed
- **Props** — immutable data passed from parent to child
- **Virtual DOM** — lightweight in-memory representation; React diffs old vs new to compute minimal DOM updates
- **Reconciliation** — process of comparing virtual DOM trees and applying minimal changes to real DOM
- **Hooks** — functions that let functional components use state and lifecycle features

**React rendering phases:**
1. **Render phase** — React calls component functions, builds virtual DOM tree (pure, no side effects)
2. **Commit phase** — React applies changes to real DOM, runs `useEffect` cleanups and effects

**Fiber architecture** — React 16+ uses a linked list of "fiber" nodes instead of recursive virtual DOM. Enables: time-slicing (break work into chunks), concurrent rendering, Suspense.

### ❌ Bad code
```jsx
// Mutating state directly — won't trigger re-render
function OrderList() {
  const [orders, setOrders] = useState([]);
  
  const addOrder = (order) => {
    orders.push(order);  // WRONG — mutating state directly
    setOrders(orders);   // same reference, React may not re-render
  };
}

// Missing key on list items — reconciliation breaks
{orders.map(order => <OrderRow order={order} />)}  // no key!

// Using index as key when order can change
{orders.map((order, index) => <OrderRow key={index} order={order} />)}
// Index keys break when items are added/removed/reordered
```

### ✅ Good code
```jsx
// Immutable state update
const addOrder = (order) => {
  setOrders(prev => [...prev, order]);  // new array reference
};

// Stable unique keys
{orders.map(order => <OrderRow key={order.id} order={order} />)}
```

### 💻 Complete working code

**React Hooks — complete guide**
```jsx
import { useState, useEffect, useCallback, useMemo, useRef, useContext, useReducer } from 'react';

// ════════════════════════════════════
// useState — component state
// ════════════════════════════════════
function Counter() {
  const [count, setCount] = useState(0);

  // Functional update — avoids stale closure
  const increment = () => setCount(prev => prev + 1);
  const decrement = () => setCount(prev => prev - 1);
  const reset = () => setCount(0);

  return (
    <div>
      <button onClick={decrement}>-</button>
      <span>{count}</span>
      <button onClick={increment}>+</button>
      <button onClick={reset}>Reset</button>
    </div>
  );
}

// ════════════════════════════════════
// useEffect — side effects
// ════════════════════════════════════
function OrderDetail({ orderId }) {
  const [order, setOrder] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    if (!orderId) return;

    // Cleanup: abort fetch when component unmounts or orderId changes
    const abortController = new AbortController();
    setLoading(true);
    setError(null);

    fetch(`/api/orders/${orderId}`, { signal: abortController.signal })
      .then(res => {
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        return res.json();
      })
      .then(data => {
        setOrder(data);
        setLoading(false);
      })
      .catch(err => {
        if (err.name === 'AbortError') return;  // cleanup, not an error
        setError(err.message);
        setLoading(false);
      });

    return () => abortController.abort();  // cleanup on unmount/dep change
  }, [orderId]);  // re-run when orderId changes

  if (loading) return <OrderSkeleton />;
  if (error) return <ErrorMessage error={error} />;
  if (!order) return null;

  return <OrderCard order={order} />;
}

// ════════════════════════════════════
// useCallback — stable function references
// ════════════════════════════════════
function OrderList({ filters }) {
  const [orders, setOrders] = useState([]);

  // Without useCallback: new function reference on every render
  // → causes child components to re-render unnecessarily
  const handleStatusChange = useCallback((orderId, newStatus) => {
    setOrders(prev => prev.map(o =>
      o.id === orderId ? { ...o, status: newStatus } : o
    ));
  }, []);  // no dependencies — function never changes

  return orders.map(order => (
    <OrderRow key={order.id} order={order} onStatusChange={handleStatusChange} />
  ));
}

// ════════════════════════════════════
// useMemo — expensive computation caching
// ════════════════════════════════════
function OrderStats({ orders }) {
  // Recomputed only when `orders` changes
  const stats = useMemo(() => ({
    total: orders.reduce((sum, o) => sum + o.totalCents, 0),
    pending: orders.filter(o => o.status === 'pending').length,
    avgOrderValue: orders.length > 0
      ? orders.reduce((sum, o) => sum + o.totalCents, 0) / orders.length
      : 0,
  }), [orders]);

  return (
    <div className="stats">
      <Stat label="Total Revenue" value={formatCents(stats.total)} />
      <Stat label="Pending Orders" value={stats.pending} />
      <Stat label="Avg Order Value" value={formatCents(stats.avgOrderValue)} />
    </div>
  );
}

// ════════════════════════════════════
// useRef — mutable value, no re-render
// ════════════════════════════════════
function SearchBox({ onSearch }) {
  const inputRef = useRef(null);
  const debounceRef = useRef(null);

  const handleChange = (e) => {
    // Debounce without triggering re-renders
    clearTimeout(debounceRef.current);
    debounceRef.current = setTimeout(() => onSearch(e.target.value), 300);
  };

  // Focus input on mount
  useEffect(() => {
    inputRef.current?.focus();
  }, []);

  return <input ref={inputRef} onChange={handleChange} placeholder="Search orders..." />;
}

// ════════════════════════════════════
// useReducer — complex state logic
// ════════════════════════════════════
const initialState = {
  orders: [],
  loading: false,
  error: null,
  filters: { status: null, search: '' },
  selectedIds: new Set(),
};

function ordersReducer(state, action) {
  switch (action.type) {
    case 'FETCH_START':
      return { ...state, loading: true, error: null };
    case 'FETCH_SUCCESS':
      return { ...state, loading: false, orders: action.payload };
    case 'FETCH_ERROR':
      return { ...state, loading: false, error: action.payload };
    case 'SELECT_ORDER':
      const selectedIds = new Set(state.selectedIds);
      if (selectedIds.has(action.payload)) {
        selectedIds.delete(action.payload);
      } else {
        selectedIds.add(action.payload);
      }
      return { ...state, selectedIds };
    case 'SET_FILTER':
      return { ...state, filters: { ...state.filters, ...action.payload } };
    default:
      return state;
  }
}

function OrdersPage() {
  const [state, dispatch] = useReducer(ordersReducer, initialState);

  useEffect(() => {
    dispatch({ type: 'FETCH_START' });
    fetchOrders(state.filters)
      .then(orders => dispatch({ type: 'FETCH_SUCCESS', payload: orders }))
      .catch(err => dispatch({ type: 'FETCH_ERROR', payload: err.message }));
  }, [state.filters]);

  return (
    <div>
      <Filters
        filters={state.filters}
        onChange={(filter) => dispatch({ type: 'SET_FILTER', payload: filter })}
      />
      <OrderTable
        orders={state.orders}
        selectedIds={state.selectedIds}
        onSelect={(id) => dispatch({ type: 'SELECT_ORDER', payload: id })}
      />
    </div>
  );
}
```

**Custom hooks — extracting reusable logic**
```jsx
// useAsync — generic async operation hook
function useAsync(asyncFn, deps = []) {
  const [state, setState] = useState({ data: null, loading: false, error: null });

  useEffect(() => {
    let cancelled = false;
    setState(s => ({ ...s, loading: true, error: null }));

    asyncFn()
      .then(data => {
        if (!cancelled) setState({ data, loading: false, error: null });
      })
      .catch(error => {
        if (!cancelled) setState(s => ({ ...s, loading: false, error: error.message }));
      });

    return () => { cancelled = true; };
  }, deps);

  return state;
}

// useFetch — HTTP data fetching
function useFetch(url, options) {
  const [state, setState] = useState({ data: null, loading: !!url, error: null });

  useEffect(() => {
    if (!url) return;
    const controller = new AbortController();
    setState(s => ({ ...s, loading: true }));

    fetch(url, { ...options, signal: controller.signal })
      .then(res => res.ok ? res.json() : Promise.reject(new Error(`HTTP ${res.status}`)))
      .then(data => setState({ data, loading: false, error: null }))
      .catch(err => {
        if (err.name !== 'AbortError') {
          setState(s => ({ ...s, loading: false, error: err.message }));
        }
      });

    return () => controller.abort();
  }, [url]);

  return state;
}

// useLocalStorage — persist state
function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(() => {
    try {
      const stored = localStorage.getItem(key);
      return stored ? JSON.parse(stored) : initialValue;
    } catch { return initialValue; }
  });

  const setStoredValue = useCallback((newValue) => {
    setValue(prev => {
      const resolved = typeof newValue === 'function' ? newValue(prev) : newValue;
      try { localStorage.setItem(key, JSON.stringify(resolved)); } catch {}
      return resolved;
    });
  }, [key]);

  return [value, setStoredValue];
}

// useDebounce
function useDebounce(value, delay = 300) {
  const [debouncedValue, setDebouncedValue] = useState(value);
  useEffect(() => {
    const timer = setTimeout(() => setDebouncedValue(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);
  return debouncedValue;
}

// Usage
function SearchOrders() {
  const [query, setQuery] = useState('');
  const debouncedQuery = useDebounce(query, 300);
  const { data: orders, loading, error } = useFetch(
    debouncedQuery ? `/api/orders?search=${encodeURIComponent(debouncedQuery)}` : null
  );

  return (
    <div>
      <input value={query} onChange={e => setQuery(e.target.value)} placeholder="Search..." />
      {loading && <Spinner />}
      {error && <ErrorMessage error={error} />}
      {orders && <OrderList orders={orders} />}
    </div>
  );
}
```

**Context API — global state without Redux for simple cases**
```jsx
// Theme context
const ThemeContext = createContext({ theme: 'light', toggleTheme: () => {} });

function ThemeProvider({ children }) {
  const [theme, setTheme] = useLocalStorage('theme', 'light');
  const toggleTheme = useCallback(() => setTheme(t => t === 'light' ? 'dark' : 'light'), []);

  useEffect(() => {
    document.documentElement.dataset.theme = theme;
  }, [theme]);

  return (
    <ThemeContext.Provider value={{ theme, toggleTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

// Custom hook for context (prevents undefined context)
function useTheme() {
  const context = useContext(ThemeContext);
  if (!context) throw new Error('useTheme must be used within ThemeProvider');
  return context;
}

// User auth context
const AuthContext = createContext(null);

function AuthProvider({ children }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    // Check existing session
    fetch('/api/auth/me')
      .then(res => res.ok ? res.json() : null)
      .then(user => { setUser(user); setLoading(false); })
      .catch(() => setLoading(false));
  }, []);

  const login = useCallback(async (credentials) => {
    const response = await fetch('/api/auth/login', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(credentials)
    });
    if (!response.ok) throw new Error('Login failed');
    const user = await response.json();
    setUser(user);
    return user;
  }, []);

  const logout = useCallback(async () => {
    await fetch('/api/auth/logout', { method: 'POST' });
    setUser(null);
  }, []);

  if (loading) return <FullScreenSpinner />;

  return (
    <AuthContext.Provider value={{ user, login, logout, isAuthenticated: !!user }}>
      {children}
    </AuthContext.Provider>
  );
}

function useAuth() {
  const context = useContext(AuthContext);
  if (!context) throw new Error('useAuth must be used within AuthProvider');
  return context;
}
```

**React.memo + performance optimization**
```jsx
// React.memo — skip re-render if props unchanged
const OrderRow = React.memo(function OrderRow({ order, onStatusChange }) {
  console.log(`Rendering row ${order.id}`);  // only when order or onStatusChange changes
  return (
    <tr>
      <td>{order.id}</td>
      <td>{order.status}</td>
      <td>
        <button onClick={() => onStatusChange(order.id, 'shipped')}>Ship</button>
      </td>
    </tr>
  );
}, (prevProps, nextProps) => {
  // Custom comparison: only re-render if these specific props change
  return prevProps.order.id === nextProps.order.id
      && prevProps.order.status === nextProps.order.status
      && prevProps.onStatusChange === nextProps.onStatusChange;
});

// Lazy loading — code splitting
const OrderAnalytics = React.lazy(() => import('./OrderAnalytics'));

function Dashboard() {
  const [showAnalytics, setShowAnalytics] = useState(false);
  return (
    <div>
      <button onClick={() => setShowAnalytics(true)}>Show Analytics</button>
      {showAnalytics && (
        <React.Suspense fallback={<Spinner />}>
          <OrderAnalytics />  {/* loaded only when shown */}
        </React.Suspense>
      )}
    </div>
  );
}
```

### ⚠️ Common mistakes
- **Stale closure in useEffect** — reading state/props from inside effect captures the value at render time; use functional updates `setState(prev => ...)` or include values in deps array
- **Infinite useEffect loop** — `useEffect(() => { setData(x) }, [data])` — effect updates data, which is a dep, which re-runs effect
- **Creating new objects in JSX** — `<Component style={{ color: 'red' }} />` — new object on every render, breaks React.memo; extract to constant outside render
- **Not handling race conditions** — user types "ab" then "abc"; "abc" result arrives before "ab" result; "ab" result overwrites; fix with abort + cancel flag

### 🎯 Best practices
- Lift state only as high as needed — don't put everything in global state
- Use React DevTools Profiler to find unnecessary re-renders
- Extract complex logic into custom hooks, not utility functions
- Prefer composition over configuration — `<Dialog title="...">` not `<Dialog config={{ title: "..." }}>`
- Use TypeScript for React projects — prevents an entire class of prop-type bugs

### ❓ Interview Q&A
**Q: When should you use `useCallback` and `useMemo`?**
A: `useCallback` for function references passed as props to memoized children — prevents unnecessary re-renders of `React.memo` components that receive callback props. `useMemo` for expensive computations that depend on specific inputs — avoids re-running heavy calculations on every render. Neither should be used by default — premature memoization adds overhead. Profile first (React DevTools), then optimize. Common mistake: wrapping every function in `useCallback` "just in case" — this actually slows things down if the child isn't memoized.

**Q: Explain the difference between controlled and uncontrolled components.**
A: Controlled: React state is the source of truth for the input's value — `<input value={state} onChange={e => setState(e.target.value)} />`. React controls the input; DOM follows React state. Uncontrolled: DOM is the source of truth — `<input defaultValue="initial" ref={inputRef} />`. You read the value via `ref.current.value` when needed (e.g., form submission). Use controlled components when you need to validate/transform input in real-time, or sync to other UI. Use uncontrolled for simple forms where you only need the value on submit.

---

## 2. React Patterns

### 📖 Definition
React patterns are established solutions for common problems: component composition, data fetching, state sharing, and performance optimization.

### 💻 Complete working code

**Compound components — flexible API**
```jsx
// Tabs component using compound pattern
const TabsContext = createContext(null);

function Tabs({ defaultTab, children }) {
  const [activeTab, setActiveTab] = useState(defaultTab);
  return (
    <TabsContext.Provider value={{ activeTab, setActiveTab }}>
      <div className="tabs">{children}</div>
    </TabsContext.Provider>
  );
}

Tabs.List = function TabsList({ children }) {
  return <div className="tab-list" role="tablist">{children}</div>;
};

Tabs.Tab = function Tab({ id, children }) {
  const { activeTab, setActiveTab } = useContext(TabsContext);
  return (
    <button
      role="tab"
      aria-selected={activeTab === id}
      onClick={() => setActiveTab(id)}
      className={activeTab === id ? 'active' : ''}
    >
      {children}
    </button>
  );
};

Tabs.Panel = function TabPanel({ id, children }) {
  const { activeTab } = useContext(TabsContext);
  if (activeTab !== id) return null;
  return <div role="tabpanel" aria-labelledby={id}>{children}</div>;
};

// Usage — flexible, no prop drilling
function OrderTabs() {
  return (
    <Tabs defaultTab="pending">
      <Tabs.List>
        <Tabs.Tab id="pending">Pending</Tabs.Tab>
        <Tabs.Tab id="shipped">Shipped</Tabs.Tab>
        <Tabs.Tab id="delivered">Delivered</Tabs.Tab>
      </Tabs.List>
      <Tabs.Panel id="pending"><PendingOrders /></Tabs.Panel>
      <Tabs.Panel id="shipped"><ShippedOrders /></Tabs.Panel>
      <Tabs.Panel id="delivered"><DeliveredOrders /></Tabs.Panel>
    </Tabs>
  );
}
```

**Render props pattern**
```jsx
function DataFetcher({ url, render }) {
  const { data, loading, error } = useFetch(url);
  return render({ data, loading, error });
}

// Usage
<DataFetcher
  url="/api/orders"
  render={({ data, loading, error }) => (
    loading ? <Spinner /> :
    error ? <Error message={error} /> :
    <OrderList orders={data} />
  )}
/>
```

**Error boundary**
```jsx
class ErrorBoundary extends React.Component {
  state = { hasError: false, error: null };

  static getDerivedStateFromError(error) {
    return { hasError: true, error };
  }

  componentDidCatch(error, info) {
    logError(error, info.componentStack);  // log to monitoring service
  }

  render() {
    if (this.state.hasError) {
      return this.props.fallback || <DefaultError error={this.state.error} />;
    }
    return this.props.children;
  }
}

// Wrap sections to prevent full page crash
<ErrorBoundary fallback={<ErrorCard message="Failed to load orders" />}>
  <OrdersSection />
</ErrorBoundary>
```

### ❓ Interview Q&A
**Q: How do you optimize a React list that renders 10,000 items?**
A: Virtual scrolling (windowing) — only render items visible in the viewport, not all 10,000. Use `react-virtual` or `@tanstack/virtual` library: calculate which indices are visible based on scroll position, render only those items with absolute positioning at their correct offsets. The DOM stays small (20-50 items visible at once); scroll feels smooth because JavaScript moves rendered items rather than creating new DOM nodes. Also consider: pagination (better UX than virtual scroll for most cases), lazy loading (load more on demand), and debouncing search/filter inputs that trigger re-renders.
