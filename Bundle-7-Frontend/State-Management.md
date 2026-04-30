# State Management

---

## 1. State Management Fundamentals

### 📖 Definition
State management is the practice of organizing, storing, and synchronizing application data (state) so that all components that need it have access to it, and the UI stays consistent with the data at all times.

### 💡 Why it exists
As React applications grow, "prop drilling" (passing data through many component layers) becomes unwieldy. State management solutions provide centralized stores that any component can subscribe to directly, eliminating prop drilling and keeping state predictable.

### 🌍 Real-world analogy
State management is like a company's shared database. Instead of each department keeping their own copies of customer records (local state / prop drilling), all departments query the same central database (global store). When any department updates a record, everyone sees the latest version immediately.

### 🔍 Deep explanation
**Types of state:**
| Type | Examples | Solution |
|------|---------|----------|
| Local UI state | Modal open/closed, form input values | `useState` |
| Shared component state | Data needed by siblings | Lift state to parent |
| Global UI state | Theme, locale, sidebar open | Context API |
| Server state | API data, cache | TanStack Query, SWR |
| URL state | Filters, pagination, active tab | Search params |
| Form state | Complex forms with validation | React Hook Form |
| Global app state | Auth, cart, complex workflows | Zustand, Redux |

**The rule:** Use the simplest solution that works.
- Local → `useState`
- Shared sibling → lift to parent + props
- Global read-mostly → Context
- Server data → TanStack Query
- Complex global → Zustand or Redux

### ❌ Bad code
```jsx
// Putting everything in global state — overkill
const store = {
  modalOpen: false,   // UI state — should be local
  inputValue: '',     // form input — should be local
  users: [],          // server state — use TanStack Query
  theme: 'light',     // good for global state
};

// Prop drilling — 5 levels deep
function Page({ currentUser }) {  // passed from App
  return <Layout currentUser={currentUser} />;
}
function Layout({ currentUser }) {
  return <Sidebar currentUser={currentUser} />;
}
function Sidebar({ currentUser }) {
  return <UserMenu currentUser={currentUser} />;
}
// ...5 levels just to show user info in UserMenu
```

### ✅ Good code
```jsx
// Right tool for right state
function OrderPage() {
  const [isModalOpen, setIsModalOpen] = useState(false);  // local UI state
  const { data: orders, isLoading } = useOrders();        // server state
  const { user } = useAuth();                              // global auth context

  return (...);
}
```

---

## 2. TanStack Query (React Query)

### 📖 Definition
TanStack Query is a server state management library that handles fetching, caching, synchronization, and updating asynchronous data in React applications. It treats server data as a first-class citizen separate from client state.

### 💡 Why it exists
Fetching data with `useEffect` + `useState` requires reimplementing caching, deduplication, refetching, loading states, error states, and stale data handling — repeatedly, for every API call. TanStack Query solves all of these correctly once.

### 🌍 Real-world analogy
TanStack Query is a smart caching mailbox. When multiple components ask for the same data (API call), it makes one request, delivers the result to all subscribers, and keeps the cached result fresh for subsequent requests — without each component independently calling the post office.

### 🔍 Deep explanation
**Key concepts:**
- `queryKey` — array that uniquely identifies a query; changes trigger refetch
- `staleTime` — how long data is considered fresh (no refetch); 0 by default
- `gcTime` (garbage collection time) — how long cached data stays in memory after all subscribers unmount
- `refetchOnWindowFocus` — auto-refetch when user returns to tab (enabled by default)
- `mutations` — for creating, updating, deleting data (POST/PUT/DELETE)
- `invalidateQueries` — marks cache stale, triggers background refetch

### 💻 Complete working code

**Setup**
```jsx
// main.jsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { ReactQueryDevtools } from '@tanstack/react-query-devtools';

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 60_000,        // data fresh for 1 minute
      gcTime: 5 * 60_000,       // keep in cache 5 minutes after unmount
      retry: 3,                 // retry failed requests 3 times
      retryDelay: attemptIndex => Math.min(1000 * 2 ** attemptIndex, 30000),
      refetchOnWindowFocus: true,
    },
    mutations: {
      retry: 1,
    },
  },
});

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <Routes />
      <ReactQueryDevtools initialIsOpen={false} />
    </QueryClientProvider>
  );
}
```

**Query hooks — API layer**
```jsx
// api/orders.js — centralized API functions
const api = {
  orders: {
    list: (filters) => fetch(`/api/orders?${new URLSearchParams(filters)}`).then(r => r.json()),
    getById: (id) => fetch(`/api/orders/${id}`).then(r => r.json()),
    create: (data) => fetch('/api/orders', { method: 'POST', body: JSON.stringify(data), headers: {'Content-Type': 'application/json'} }).then(r => r.json()),
    cancel: (id, reason) => fetch(`/api/orders/${id}/cancel`, { method: 'POST', body: JSON.stringify({ reason }), headers: {'Content-Type': 'application/json'} }).then(r => r.json()),
    update: (id, data) => fetch(`/api/orders/${id}`, { method: 'PATCH', body: JSON.stringify(data), headers: {'Content-Type': 'application/json'} }).then(r => r.json()),
  }
};

// hooks/useOrders.js — query hooks as the interface for components
export function useOrders(filters = {}) {
  return useQuery({
    queryKey: ['orders', filters],  // key includes filters — different filters = different cache
    queryFn: () => api.orders.list(filters),
    select: (data) => data.content,  // transform response
  });
}

export function useOrder(id) {
  return useQuery({
    queryKey: ['orders', id],
    queryFn: () => api.orders.getById(id),
    enabled: !!id,  // don't fetch if id is null/undefined
    staleTime: 30_000,  // order details: fresh for 30 seconds
  });
}

// Prefetch on hover for faster navigation
export function usePrefetchOrder() {
  const queryClient = useQueryClient();
  return (id) => queryClient.prefetchQuery({
    queryKey: ['orders', id],
    queryFn: () => api.orders.getById(id),
  });
}

// Mutation hooks
export function usePlaceOrder() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: api.orders.create,

    // Optimistic update — UI updates before server confirms
    onMutate: async (newOrder) => {
      await queryClient.cancelQueries({ queryKey: ['orders'] });
      const previousOrders = queryClient.getQueryData(['orders', {}]);

      queryClient.setQueryData(['orders', {}], (old) => ({
        ...old,
        content: [{ ...newOrder, id: 'temp-' + Date.now(), status: 'pending' }, ...old.content]
      }));

      return { previousOrders };  // context for rollback
    },

    // Rollback on error
    onError: (err, newOrder, context) => {
      queryClient.setQueryData(['orders', {}], context.previousOrders);
      toast.error('Failed to place order: ' + err.message);
    },

    // Sync with server on success or error
    onSettled: () => {
      queryClient.invalidateQueries({ queryKey: ['orders'] });
    },

    onSuccess: (data) => {
      toast.success(`Order ${data.id} placed successfully!`);
    },
  });
}

export function useCancelOrder() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: ({ id, reason }) => api.orders.cancel(id, reason),
    onSuccess: (data, { id }) => {
      // Update single order in cache
      queryClient.setQueryData(['orders', id], data);
      // Invalidate order list (status changed)
      queryClient.invalidateQueries({ queryKey: ['orders'] });
      toast.success('Order cancelled');
    },
    onError: (err) => {
      toast.error('Failed to cancel order: ' + err.message);
    },
  });
}
```

**Using query hooks in components**
```jsx
function OrdersPage() {
  const [filters, setFilters] = useState({ status: '', page: 0 });
  const { data: orders, isLoading, isError, error, isFetching } = useOrders(filters);
  const { mutate: placeOrder, isPending: isPlacing } = usePlaceOrder();
  const prefetchOrder = usePrefetchOrder();

  if (isLoading) return <OrderListSkeleton />;
  if (isError) return <ErrorMessage message={error.message} onRetry={() => refetch()} />;

  return (
    <div>
      {isFetching && <RefetchIndicator />}  {/* background refresh indicator */}

      <OrderFilters filters={filters} onChange={setFilters} />

      <ul>
        {orders?.map(order => (
          <li key={order.id}
              onMouseEnter={() => prefetchOrder(order.id)}>  {/* prefetch on hover */}
            <Link to={`/orders/${order.id}`}>{order.id}</Link>
            <StatusBadge status={order.status} />
          </li>
        ))}
      </ul>

      <button
        onClick={() => placeOrder({ items: [], customerId: 'user-1' })}
        disabled={isPlacing}
      >
        {isPlacing ? 'Placing...' : 'Place Order'}
      </button>
    </div>
  );
}

function OrderDetailPage({ orderId }) {
  const { data: order, isLoading } = useOrder(orderId);
  const { mutate: cancelOrder, isPending } = useCancelOrder();

  if (isLoading) return <OrderDetailSkeleton />;

  return (
    <div>
      <h1>Order {order.id}</h1>
      <StatusBadge status={order.status} />
      <button
        onClick={() => cancelOrder({ id: order.id, reason: 'Customer request' })}
        disabled={isPending || order.status !== 'pending'}
      >
        {isPending ? 'Cancelling...' : 'Cancel Order'}
      </button>
    </div>
  );
}
```

**Infinite query — pagination**
```jsx
function InfiniteOrderList() {
  const {
    data,
    fetchNextPage,
    hasNextPage,
    isFetchingNextPage,
  } = useInfiniteQuery({
    queryKey: ['orders', 'infinite'],
    queryFn: ({ pageParam = 0 }) => api.orders.list({ page: pageParam, size: 20 }),
    getNextPageParam: (lastPage) =>
      lastPage.hasNext ? lastPage.page + 1 : undefined,
    initialPageParam: 0,
  });

  const orders = data?.pages.flatMap(page => page.content) ?? [];

  // Intersection observer for infinite scroll
  const loadMoreRef = useRef(null);
  useEffect(() => {
    const observer = new IntersectionObserver(entries => {
      if (entries[0].isIntersecting && hasNextPage && !isFetchingNextPage) {
        fetchNextPage();
      }
    });
    if (loadMoreRef.current) observer.observe(loadMoreRef.current);
    return () => observer.disconnect();
  }, [hasNextPage, isFetchingNextPage, fetchNextPage]);

  return (
    <div>
      {orders.map(order => <OrderCard key={order.id} order={order} />)}
      <div ref={loadMoreRef}>
        {isFetchingNextPage ? <Spinner /> : hasNextPage ? 'Scroll for more' : 'All orders loaded'}
      </div>
    </div>
  );
}
```

### ⚠️ Common mistakes
- **Putting server data in useState** — double-source-of-truth; use TanStack Query as the cache
- **Broad query invalidation** — `invalidateQueries({ queryKey: ['orders'] })` invalidates ALL order queries (list, detail); be specific if possible
- **Missing `enabled` on dependent queries** — querying for order detail before having the ID causes unnecessary requests with `undefined`
- **Not handling `error` state** — `isLoading` check without `isError` check leaves broken UI on network failure

### 🎯 Best practices
- Use query keys as arrays with increasing specificity: `['orders']`, `['orders', filters]`, `['orders', id]`
- Set `staleTime` based on data freshness requirements — price data: 0s; user profile: 5min; config: 1hr
- Use optimistic updates for mutations that feel instant (reorders, toggles, likes)
- Prefetch data on hover for navigation links
- Use TanStack Query DevTools in development — see cache state, invalidations

### ❓ Interview Q&A
**Q: What is `staleTime` vs `gcTime` (cacheTime) in React Query?**
A: `staleTime` — how long after fetching data is considered "fresh." During stale time, React Query serves cached data without refetching (even on component mount or window focus). After stale time, data is "stale" — React Query still serves it from cache immediately (no loading state) but triggers a background refetch. `gcTime` (garbage collection time) — how long cached data is kept in memory after the last subscriber unmounts. Default 5 minutes. If you navigate away and come back within 5 minutes, you see cached data instantly (then background refetch if stale). After 5 minutes, cache is cleared and the next visit shows a loading state.

---

## 3. Zustand — Lightweight Global State

### 📖 Definition
Zustand is a small, fast state management library for React. Unlike Redux, it has minimal boilerplate — create a store as a hook, update state using simple functions.

### 💡 Why it exists
Redux adds significant complexity (actions, reducers, selectors, middleware) for simple global state needs. Context API causes all consumers to re-render on any change. Zustand is a lightweight middle ground: global state with fine-grained subscription and minimal boilerplate.

### 💻 Complete working code

```jsx
import { create } from 'zustand';
import { devtools, persist, subscribeWithSelector } from 'zustand/middleware';

// ════════════════════════════════════
// Cart Store
// ════════════════════════════════════
const useCartStore = create(
  devtools(
    persist(
      (set, get) => ({
        // State
        items: [],
        couponCode: null,

        // Computed values (derived state)
        get subtotal() {
          return get().items.reduce((sum, item) => sum + item.quantity * item.price, 0);
        },
        get itemCount() {
          return get().items.reduce((sum, item) => sum + item.quantity, 0);
        },

        // Actions
        addItem: (product) => set((state) => {
          const existing = state.items.find(i => i.id === product.id);
          if (existing) {
            return {
              items: state.items.map(i =>
                i.id === product.id
                  ? { ...i, quantity: i.quantity + 1 }
                  : i
              )
            };
          }
          return { items: [...state.items, { ...product, quantity: 1 }] };
        }, false, 'cart/addItem'),

        removeItem: (productId) => set(
          state => ({ items: state.items.filter(i => i.id !== productId) }),
          false,
          'cart/removeItem'
        ),

        updateQuantity: (productId, quantity) => set(
          state => ({
            items: quantity === 0
              ? state.items.filter(i => i.id !== productId)
              : state.items.map(i => i.id === productId ? { ...i, quantity } : i)
          }),
          false,
          'cart/updateQuantity'
        ),

        clearCart: () => set({ items: [] }, false, 'cart/clear'),

        applyCoupon: (code) => set({ couponCode: code }, false, 'cart/applyCoupon'),
      }),
      {
        name: 'shopping-cart',    // localStorage key
        partialize: (state) => ({ items: state.items }),  // only persist items, not functions
      }
    ),
    { name: 'CartStore' }  // DevTools name
  )
);

// ════════════════════════════════════
// Usage in components
// ════════════════════════════════════

// Fine-grained subscription — only re-renders when items count changes
function CartBadge() {
  const itemCount = useCartStore(state => state.itemCount);
  return <span className="badge">{itemCount}</span>;
}

// Multiple slices — component re-renders only when selected values change
function CartSummary() {
  const { subtotal, items } = useCartStore(state => ({
    subtotal: state.subtotal,
    items: state.items,
  }));
  const clearCart = useCartStore(state => state.clearCart);

  return (
    <div>
      <p>Items: {items.length}</p>
      <p>Subtotal: ${subtotal / 100}</p>
      <button onClick={clearCart}>Clear Cart</button>
    </div>
  );
}

// Product card — only subscribes to addItem action (stable reference, no re-renders)
function ProductCard({ product }) {
  const addItem = useCartStore(state => state.addItem);
  return (
    <div>
      <h3>{product.name}</h3>
      <button onClick={() => addItem(product)}>Add to Cart</button>
    </div>
  );
}

// ════════════════════════════════════
// Auth Store
// ════════════════════════════════════
const useAuthStore = create(
  devtools(
    subscribeWithSelector((set) => ({
      user: null,
      isLoading: true,
      error: null,

      initialize: async () => {
        set({ isLoading: true });
        try {
          const user = await fetch('/api/auth/me').then(r => r.ok ? r.json() : null);
          set({ user, isLoading: false });
        } catch {
          set({ user: null, isLoading: false });
        }
      },

      login: async (credentials) => {
        set({ error: null });
        try {
          const user = await fetch('/api/auth/login', {
            method: 'POST',
            body: JSON.stringify(credentials),
            headers: { 'Content-Type': 'application/json' }
          }).then(r => r.json());
          set({ user });
          return user;
        } catch (err) {
          set({ error: err.message });
          throw err;
        }
      },

      logout: async () => {
        await fetch('/api/auth/logout', { method: 'POST' });
        set({ user: null });
      },
    })),
    { name: 'AuthStore' }
  )
);

// Subscribe to auth changes (outside React)
useAuthStore.subscribe(
  state => state.user,
  (user) => {
    if (!user) {
      window.location.href = '/login';
    }
  }
);

// ════════════════════════════════════
// Slice pattern — organize large stores
// ════════════════════════════════════
const createNotificationSlice = (set) => ({
  notifications: [],
  addNotification: (notification) => set(state => ({
    notifications: [...state.notifications, { id: Date.now(), ...notification }]
  })),
  removeNotification: (id) => set(state => ({
    notifications: state.notifications.filter(n => n.id !== id)
  })),
});

const createUISlice = (set) => ({
  isSidebarOpen: false,
  toggleSidebar: () => set(state => ({ isSidebarOpen: !state.isSidebarOpen })),
  isModalOpen: false,
  setModalOpen: (open) => set({ isModalOpen: open }),
});

// Combine slices
const useAppStore = create(devtools(
  (...args) => ({
    ...createNotificationSlice(...args),
    ...createUISlice(...args),
  }),
  { name: 'AppStore' }
));
```

### ⚠️ Common mistakes
- **Subscribing to the whole store** — `useStore()` with no selector makes component re-render on any store change; always select specific state: `useStore(s => s.items)`
- **Storing derived state** — `totalPrice` as stored state instead of computed; update it on every item change; instead compute in selector or component
- **Using Zustand for server data** — use TanStack Query; don't manually manage fetch state in Zustand

### 🎯 Best practices
- Use selectors to subscribe to specific state slices (fine-grained subscriptions)
- Use `devtools` middleware in development for Redux DevTools integration
- Use `persist` middleware to restore important state (cart, theme, auth) from localStorage
- Use slice pattern for large stores to keep related state together
- Keep Zustand for client-only UI state; use TanStack Query for server data

### ❓ Interview Q&A
**Q: When would you choose Zustand over Redux Toolkit?**
A: Zustand for: smaller to medium applications, rapid prototyping, when simplicity is the priority, teams without Redux experience. Redux Toolkit for: large enterprise applications needing strict conventions, complex state interactions requiring Redux middleware ecosystem, teams with existing Redux knowledge and tooling, apps needing time-travel debugging extensively. Both use immutable state and support DevTools. The practical difference: Zustand is ~2KB vs Redux Toolkit's ~15KB, and Zustand requires ~90% less boilerplate for the same functionality.

**Q: How does TanStack Query differ from Redux for managing API data?**
A: Redux treats server data like any other global state — you manually write actions, reducers, selectors, and loading/error states. TanStack Query treats server data specially: it understands that server data can be stale, can be refetched, has loading/error states, and can be cached. TanStack Query automatically handles: deduplication (one request for multiple subscribers), background refetch on window focus, stale-while-revalidate, optimistic updates with rollback, pagination, and infinite scrolling. With Redux, you build all of this manually or add RTK Query. TanStack Query is the right tool for server state; Zustand/Redux for client state.
