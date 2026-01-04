import React, { useState, useEffect, useMemo } from 'react';

const App = () => {
  const [products, setProducts] = useState([]);
  const [cart, setCart] = useState([]);
  const [loading, setLoading] = useState(true);
  
  // Filter/Sort State
  const [search, setSearch] = useState('');
  const [category, setCategory] = useState('all');
  const [sortOrder, setSortOrder] = useState('');

  // 1. Fetch Products
  useEffect(() => {
    fetch('https://fakestoreapi.com/products')
      .then(res => res.json())
      .then(data => {
        // Adding a mock "stock" property since FakeStoreAPI doesn't provide it
        const productsWithStock = data.map(p => ({ ...p, stock: Math.floor(Math.random() * 10) }));
        setProducts(productsWithStock);
        setLoading(false);
      });
  }, []);

  // 2. Filter & Sort Logic (Combined)
  const filteredProducts = useMemo(() => {
    return products
      .filter(p => p.title.toLowerCase().includes(search.toLowerCase()))
      .filter(p => (category === 'all' ? true : p.category === category))
      .sort((a, b) => {
        if (sortOrder === 'low') return a.price - b.price;
        if (sortOrder === 'high') return b.price - a.price;
        return 0;
      });
  }, [products, search, category, sortOrder]);

  // 3. Cart Actions
  const addToCart = (product) => {
    setCart(prev => {
      const existing = prev.find(item => item.id === product.id);
      if (existing) {
        if (existing.quantity >= product.stock) return prev; // Rule: Cannot exceed stock
        return prev.map(item => item.id === product.id ? { ...item, quantity: item.quantity + 1 } : item);
      }
      return [...prev, { ...product, quantity: 1 }];
    });
  };

  const updateQuantity = (id, delta) => {
    setCart(prev => prev.map(item => {
      if (item.id === id) {
        const newQty = item.quantity + delta;
        const product = products.find(p => p.id === id);
        if (newQty > 0 && newQty <= product.stock) return { ...item, quantity: newQty };
      }
      return item;
    }));
  };

  const removeFromCart = (id) => setCart(prev => prev.filter(item => item.id !== id));

  const clearFilters = () => {
    setSearch('');
    setCategory('all');
    setSortOrder('');
  };

  // 4. Calculated Totals
  const cartTotal = cart.reduce((sum, item) => sum + item.price * item.quantity, 0);
  const cartCount = cart.reduce((sum, item) => sum + item.quantity, 0);

  if (loading) return <div className="flex justify-center items-center h-screen font-bold">Loading Store...</div>;

  return (
    <div className="max-w-7xl mx-auto p-4 flex flex-col md:flex-row gap-6">
      
      {/* LEFT: Product Section */}
      <div className="flex-1">
        <h1 className="text-3xl font-bold mb-6 underline decoration-blue-500">Mini E-Commerce</h1>
        
        {/* Filters & Search */}
        <div className="bg-gray-100 p-4 rounded-lg mb-6 grid grid-cols-1 md:grid-cols-4 gap-4 items-end">
          <div>
            <label className="block text-sm font-medium">Search</label>
            <input 
              type="text" value={search} onChange={(e) => setSearch(e.target.value)}
              placeholder="Search products..." className="w-full p-2 border rounded"
            />
          </div>
          <div>
            <label className="block text-sm font-medium">Category</label>
            <select value={category} onChange={(e) => setCategory(e.target.value)} className="w-full p-2 border rounded">
              <option value="all">All Categories</option>
              {[...new Set(products.map(p => p.category))].map(cat => (
                <option key={cat} value={cat}>{cat}</option>
              ))}
            </select>
          </div>
          <div>
            <label className="block text-sm font-medium">Sort Price</label>
            <select value={sortOrder} onChange={(e) => setSortOrder(e.target.value)} className="w-full p-2 border rounded">
              <option value="">Default</option>
              <option value="low">Low → High</option>
              <option value="high">High → Low</option>
            </select>
          </div>
          <button onClick={clearFilters} className="bg-gray-500 text-white p-2 rounded hover:bg-gray-600">Clear</button>
        </div>

        {/* Product Grid */}
        <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
          {filteredProducts.map(product => (
            <div key={product.id} className="border p-4 rounded shadow-sm hover:shadow-md transition bg-white flex flex-col">
              <img src={product.image} alt={product.title} className="h-40 object-contain mb-4" />
              <h3 className="font-bold truncate text-sm">{product.title}</h3>
              <p className="text-gray-500 text-xs mb-2 uppercase tracking-widest">{product.category}</p>
              <div className="mt-auto">
                <p className="text-lg font-bold">${product.price.toFixed(2)}</p>
                <p className={`text-xs mb-2 ${product.stock > 0 ? 'text-green-600' : 'text-red-600'}`}>
                  {product.stock > 0 ? `In Stock (${product.stock})` : 'Out of Stock'}
                </p>
                <button 
                  disabled={product.stock === 0}
                  onClick={() => addToCart(product)}
                  className={`w-full py-2 rounded text-white ${product.stock > 0 ? 'bg-blue-600 hover:bg-blue-700' : 'bg-gray-300 cursor-not-allowed'}`}
                >
                  Add to Cart
                </button>
              </div>
            </div>
          ))}
        </div>
      </div>

      {/* RIGHT: Cart Section */}
      <div className="w-full md:w-80 bg-white border-l p-4 h-fit sticky top-4">
        <h2 className="text-xl font-bold mb-4 border-b pb-2">Shopping Cart ({cartCount})</h2>
        {cart.length === 0 ? (
          <p className="text-gray-400 italic">Your cart is empty.</p>
        ) : (
          <div className="space-y-4">
            {cart.map(item => (
              <div key={item.id} className="flex flex-col gap-1 border-b pb-2">
                <div className="flex justify-between">
                  <span className="text-sm font-medium truncate w-32">{item.title}</span>
                  <button onClick={() => removeFromCart(item.id)} className="text-red-500 text-xs">Remove</button>
                </div>
                <div className="flex justify-between items-center">
                  <div className="flex items-center gap-2">
                    <button onClick={() => updateQuantity(item.id, -1)} className="px-2 border rounded">-</button>
                    <span className="text-sm">{item.quantity}</span>
                    <button onClick={() => updateQuantity(item.id, 1)} className="px-2 border rounded">+</button>
                  </div>
                  <span className="text-sm font-bold">${(item.price * item.quantity).toFixed(2)}</span>
                </div>
              </div>
            ))}
            <div className="pt-4 border-t">
              <div className="flex justify-between text-xl font-bold">
                <span>Total:</span>
                <span>${cartTotal.toFixed(2)}</span>
              </div>
              <button className="w-full mt-4 bg-green-600 text-white py-3 rounded-lg font-bold hover:bg-green-700 transition">
                Checkout
              </button>
            </div>
          </div>
        )}
      </div>
    </div>
  );
};

export default App;
