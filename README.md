# Tiendaonlinebapimport React, { useState, useEffect, useMemo } from 'react';
import { 
  ShoppingCart, Search, Menu, X, ChevronRight, User, Lock, 
  Trash2, Plus, Edit, Save, Eye, Phone, Mail, MapPin, 
  Facebook, Instagram, CheckCircle, AlertCircle, FileText, 
  Truck, ArrowRight, ShieldCheck, Leaf, LayoutDashboard, 
  Package, Settings, LogOut
} from 'lucide-react';
import { initializeApp } from 'firebase/app';
import { 
  getAuth, signInWithEmailAndPassword, signOut, onAuthStateChanged, 
  createUserWithEmailAndPassword, updateProfile, signInAnonymously, signInWithCustomToken 
} from 'firebase/auth';
import { 
  getFirestore, collection, doc, getDocs, setDoc, addDoc, 
  updateDoc, deleteDoc, query, orderBy, onSnapshot, serverTimestamp 
} from 'firebase/firestore';

// --- CONFIGURACIÓN FIREBASE ---
const firebaseConfig = JSON.parse(__firebase_config);
const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const db = getFirestore(app);
const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';

// --- TIPOS ---
type Product = {
  id: string;
  name: string;
  price: number;
  category: string;
  description: string;
  benefits: string[];
  usage: string;
  ingredients: string;
  warnings: string;
  image: string;
  isNew: boolean;
  isBestseller: boolean;
  active: boolean;
};

type CartItem = Product & { quantity: number };

type SiteConfig = {
  heroTitle: string;
  heroSubtitle: string;
  heroImage: string;
  whatsapp: string;
  email: string;
  address: string;
  terms: string;
  privacy: string;
  shipping: string;
  returns: string;
};

// --- DATOS SEMILLA (19 PRODUCTOS) ---
const SEED_PRODUCTS: Omit<Product, 'id'>[] = [
  { name: "Proteína Vegana Vainilla", price: 45.00, category: "Suplementos", description: "Proteína a base de guisante y arroz.", benefits: ["25g proteína", "Sin gluten", "Sabor natural"], usage: "Mezclar 1 scoop con agua.", ingredients: "Proteína de guisante, stevia.", warnings: "Consulte a su médico.", image: "https://images.unsplash.com/photo-1579722820308-d74e571900a9?auto=format&fit=crop&q=80&w=800", isNew: true, isBestseller: true, active: true },
  { name: "Ashwagandha KSM-66", price: 28.50, category: "Adaptógenos", description: "Raíz para reducir el estrés.", benefits: ["Reduce cortisol", "Mejora sueño"], usage: "2 cápsulas noche.", ingredients: "Raíz de Ashwagandha.", warnings: "No en embarazo.", image: "https://images.unsplash.com/photo-1546868871-7041f2a55e12?auto=format&fit=crop&q=80&w=800", isNew: false, isBestseller: true, active: true },
  { name: "Magnesio Bisglicinado", price: 22.00, category: "Minerales", description: "Alta absorción para recuperación.", benefits: ["Relajación muscular", "Mejor descanso"], usage: "1 cápsula cena.", ingredients: "Bisglicinato de magnesio.", warnings: "Ninguna.", image: "https://images.unsplash.com/photo-1584308666744-24d5c474f2ae?auto=format&fit=crop&q=80&w=800", isNew: false, isBestseller: true, active: true },
  { name: "Omega 3 Premium", price: 35.00, category: "Suplementos", description: "Aceite de pescado salvaje.", benefits: ["Salud cardiovascular", "Cerebro"], usage: "2 cápsulas comida.", ingredients: "Aceite de pescado.", warnings: "Alergia pescado.", image: "https://images.unsplash.com/photo-1626074219468-b78917833005?auto=format&fit=crop&q=80&w=800", isNew: false, isBestseller: false, active: true },
  { name: "Mat de Yoga Corcho", price: 89.90, category: "Accesorios", description: "Antideslizante y ecológico.", benefits: ["Agarre superior", "Sostenible"], usage: "Práctica diaria.", ingredients: "Corcho natural.", warnings: "Limpiar con paño húmedo.", image: "https://images.unsplash.com/photo-1601925260368-ae2f83cf8b7f?auto=format&fit=crop&q=80&w=800", isNew: true, isBestseller: false, active: true },
  { name: "Aceite Esencial Lavanda", price: 18.00, category: "Aromaterapia", description: "Pura lavanda francesa.", benefits: ["Calma", "Antiséptico"], usage: "Difusor o tópico.", ingredients: "Lavandula angustifolia.", warnings: "No ingerir.", image: "https://images.unsplash.com/photo-1608571423902-eed4a5ad8108?auto=format&fit=crop&q=80&w=800", isNew: false, isBestseller: true, active: true },
  { name: "Colágeno Hidrolizado", price: 42.00, category: "Belleza", description: "Péptidos bioactivos.", benefits: ["Piel firme", "Articulaciones"], usage: "10g en batido.", ingredients: "Colágeno bovino.", warnings: "Veganos abstenerse.", image: "https://images.unsplash.com/photo-1598440947619-2c35fc9b90aa?auto=format&fit=crop&q=80&w=800", isNew: false, isBestseller: true, active: true },
  { name: "Té Matcha Ceremonial", price: 30.00, category: "Superfoods", description: "Té verde en polvo japonés.", benefits: ["Energía estable", "Antioxidantes"], usage: "Batir con agua caliente.", ingredients: "Té verde.", warnings: "Contiene cafeína.", image: "https://images.unsplash.com/photo-1582793988951-9aed5509eb97?auto=format&fit=crop&q=80&w=800", isNew: true, isBestseller: false, active: true },
  { name: "Difusor Ultrasónico", price: 55.00, category: "Hogar", description: "Humidificador de cerámica.", benefits: ["Ambiente relajante", "Luz tenue"], usage: "Con aceites esenciales.", ingredients: "Cerámica, plástico BPA free.", warnings: "Mantener seco.", image: "https://images.unsplash.com/photo-1602143407151-11115a329496?auto=format&fit=crop&q=80&w=800", isNew: false, isBestseller: false, active: true },
  { name: "Vitamina D3 + K2", price: 20.00, category: "Vitaminas", description: "Soporte óseo e inmune.", benefits: ["Huesos fuertes", "Inmunidad"], usage: "1 gota diaria.", ingredients: "MCT Oil, Vitamina D3.", warnings: "Exceso calcifica.", image: "https://images.unsplash.com/photo-1620916566398-39f1143ab7be?auto=format&fit=crop&q=80&w=800", isNew: false, isBestseller: true, active: true },
  { name: "Espirulina Orgánica", price: 26.00, category: "Superfoods", description: "Alga rica en nutrientes.", benefits: ["Detox", "Hierro"], usage: "6 tabletas día.", ingredients: "Espirulina pura.", warnings: "Fenilcetonúricos.", image: "https://images.unsplash.com/photo-1564518088768-46820c749729?auto=format&fit=crop&q=80&w=800", isNew: false, isBestseller: false, active: true },
  { name: "Crema Facial Retinol", price: 50.00, category: "Belleza", description: "Antiedad nocturna.", benefits: ["Renovación celular", "Arrugas"], usage: "Noche.", ingredients: "Retinol 0.5%.", warnings: "Usar SPF día.", image: "https://images.unsplash.com/photo-1616750819456-5c220f7727a8?auto=format&fit=crop&q=80&w=800", isNew: true, isBestseller: false, active: true },
  { name: "Cojín Meditación Zafu", price: 40.00, category: "Accesorios", description: "Relleno de trigo sarraceno.", benefits: ["Postura correcta", "Comodidad"], usage: "Sentarse.", ingredients: "Algodón orgánico.", warnings: "No lavar relleno.", image: "https://images.unsplash.com/photo-1591228127791-8e2eaef098d3?auto=format&fit=crop&q=80&w=800", isNew: false, isBestseller: false, active: true },
  { name: "Botella Agua Cristal", price: 25.00, category: "Accesorios", description: "Con funda de silicona.", benefits: ["Sabor puro", "Ecológico"], usage: "Hidratación.", ingredients: "Vidrio borosilicato.", warnings: "Frágil.", image: "https://images.unsplash.com/photo-1602143407151-11115a329496?auto=format&fit=crop&q=80&w=800", isNew: false, isBestseller: false, active: true },
  { name: "Vela Soja Eucalipto", price: 22.00, category: "Hogar", description: "Cera natural aromática.", benefits: ["Respira mejor", "Relax"], usage: "Encender máx 4h.", ingredients: "Cera soja, aceites.", warnings: "No dejar sola.", image: "https://images.unsplash.com/photo-1603006905003-be475563bc59?auto=format&fit=crop&q=80&w=800", isNew: true, isBestseller: false, active: true },
  { name: "Probióticos 50B", price: 38.00, category: "Suplementos", description: "Salud digestiva completa.", benefits: ["Microbiota", "Digestión"], usage: "1 en ayunas.", ingredients: "Lactobacillus, Bifidobacterium.", warnings: "Refrigerar.", image: "https://images.unsplash.com/photo-1579722820308-d74e571900a9?auto=format&fit=crop&q=80&w=800", isNew: false, isBestseller: true, active: true },
  { name: "Barra Champú Sólido", price: 15.00, category: "Belleza", description: "Sin plásticos.", benefits: ["Eco-friendly", "Dura mucho"], usage: "Frotar en pelo.", ingredients: "Coco, Karité.", warnings: "Ojos.", image: "https://images.unsplash.com/photo-1616750819456-5c220f7727a8?auto=format&fit=crop&q=80&w=800", isNew: false, isBestseller: false, active: true },
  { name: "Kit Inicio Yoga", price: 120.00, category: "Packs", description: "Mat + Bloques + Correa.", benefits: ["Ahorro", "Todo en uno"], usage: "Práctica.", ingredients: "Varios.", warnings: "Ninguna.", image: "https://images.unsplash.com/photo-1601925260368-ae2f83cf8b7f?auto=format&fit=crop&q=80&w=800", isNew: true, isBestseller: false, active: true },
  { name: "Tónico Facial Rosas", price: 24.00, category: "Belleza", description: "Hidratación ligera.", benefits: ["Refresca", "Equilibra pH"], usage: "Spray cara.", ingredients: "Agua de rosas.", warnings: "Ojos.", image: "https://images.unsplash.com/photo-1598440947619-2c35fc9b90aa?auto=format&fit=crop&q=80&w=800", isNew: false, isBestseller: false, active: true },
];

const DEFAULT_CONFIG: SiteConfig = {
  heroTitle: "Equilibrio Natural para tu Vida",
  heroSubtitle: "Productos seleccionados éticamente para potenciar tu bienestar físico y mental.",
  heroImage: "https://images.unsplash.com/photo-1544367563-12123d8965cd?auto=format&fit=crop&q=80&w=1600",
  whatsapp: "593999999999",
  email: "hola@bienestar.com",
  address: "Calle Naturaleza 123, Ciudad",
  terms: "Términos y condiciones de uso...",
  privacy: "Política de privacidad...",
  shipping: "Envíos a todo el país en 48 horas.",
  returns: "Cambios hasta 30 días después de la compra."
};

// --- UTILS ---
const formatCurrency = (val: number) => `$${val.toFixed(2)}`;

// --- COMPONENTS ---

export default function App() {
  const [view, setView] = useState<'home' | 'catalog' | 'product' | 'cart' | 'checkout' | 'admin' | 'legal'>('home');
  const [activeProduct, setActiveProduct] = useState<Product | null>(null);
  const [activeLegal, setActiveLegal] = useState<string>('');
  
  // State: Data
  const [products, setProducts] = useState<Product[]>([]);
  const [cart, setCart] = useState<CartItem[]>([]);
  const [config, setConfig] = useState<SiteConfig>(DEFAULT_CONFIG);
  const [user, setUser] = useState<any>(null);
  const [loading, setLoading] = useState(true);

  // --- INITIALIZATION ---
  useEffect(() => {
    // 1. First, setup Auth
    const initAuth = async () => {
      if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
        await signInWithCustomToken(auth, __initial_auth_token);
      } else {
        await signInAnonymously(auth);
      }
    };
    initAuth();

    // Listen for auth changes
    const unsubscribeAuth = onAuthStateChanged(auth, (u) => {
      setUser(u);
    });
    
    return () => unsubscribeAuth();
  }, []);

  // 2. Second, fetch Data ONLY when User is defined
  useEffect(() => {
    if (!user) return; // Stop here if no auth yet

    // Data Listeners
    const productsRef = collection(db, 'artifacts', appId, 'public', 'data', 'products');
    const unsubProducts = onSnapshot(productsRef, (snap) => {
      const items: Product[] = [];
      snap.forEach(doc => items.push({ id: doc.id, ...doc.data() } as Product));
      setProducts(items);
      setLoading(false);
    }, (error) => console.error("Error fetching products", error));

    const configRef = doc(db, 'artifacts', appId, 'public', 'data', 'config', 'site_settings');
    const unsubConfig = onSnapshot(configRef, (docSnap) => {
      if (docSnap.exists()) {
        setConfig(docSnap.data() as SiteConfig);
      }
    });

    return () => {
      unsubProducts();
      unsubConfig();
    };
  }, [user]); // Dependencies include 'user'

  // --- CART ACTIONS ---
  const addToCart = (product: Product, qty: number = 1) => {
    setCart(prev => {
      const existing = prev.find(p => p.id === product.id);
      if (existing) {
        return prev.map(p => p.id === product.id ? { ...p, quantity: p.quantity + qty } : p);
      }
      return [...prev, { ...product, quantity: qty }];
    });
  };

  const updateCartQty = (id: string, delta: number) => {
    setCart(prev => prev.map(item => {
      if (item.id === id) {
        const newQty = item.quantity + delta;
        return newQty > 0 ? { ...item, quantity: newQty } : item;
      }
      return item;
    }));
  };

  const removeFromCart = (id: string) => {
    setCart(prev => prev.filter(item => item.id !== id));
  };

  const clearCart = () => setCart([]);

  // --- NAVIGATION HELPERS ---
  const goProduct = (p: Product) => { setActiveProduct(p); setView('product'); window.scrollTo(0,0); };
  const goLegal = (type: string) => { setActiveLegal(type); setView('legal'); window.scrollTo(0,0); };

  // --- RENDER ---
  return (
    <div className="min-h-screen bg-stone-50 font-sans text-stone-800 flex flex-col">
      {/* Navbar */}
      <nav className="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-stone-200 shadow-sm">
        <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div className="flex justify-between items-center h-16">
            <div className="flex items-center cursor-pointer" onClick={() => setView('home')}>
              <Leaf className="h-8 w-8 text-emerald-600 mr-2" />
              <span className="text-xl font-bold tracking-tight text-emerald-900">Naturaleza<span className="text-emerald-600">Viva</span></span>
            </div>
            
            <div className="hidden md:flex space-x-8 text-stone-600 font-medium">
              <button onClick={() => setView('home')} className={`hover:text-emerald-600 ${view === 'home' ? 'text-emerald-600' : ''}`}>Inicio</button>
              <button onClick={() => setView('catalog')} className={`hover:text-emerald-600 ${view === 'catalog' ? 'text-emerald-600' : ''}`}>Catálogo</button>
              <button onClick={() => goLegal('about')} className="hover:text-emerald-600">Nosotros</button>
            </div>

            <div className="flex items-center space-x-4">
              <button className="relative p-2 text-stone-600 hover:text-emerald-600 transition-colors" onClick={() => setView('cart')}>
                <ShoppingCart className="h-6 w-6" />
                {cart.length > 0 && (
                  <span className="absolute top-1 right-0 bg-emerald-600 text-white text-[10px] font-bold px-1.5 py-0.5 rounded-full">
                    {cart.reduce((acc, item) => acc + item.quantity, 0)}
                  </span>
                )}
              </button>
              {/* Mobile Menu Button would go here */}
            </div>
          </div>
        </div>
      </nav>

      {/* Main Content Router */}
      <main className="flex-grow">
        {loading ? (
          <div className="flex items-center justify-center h-96 text-emerald-600">
            <div className="flex flex-col items-center">
              <div className="animate-spin rounded-full h-12 w-12 border-b-2 border-emerald-600 mb-4"></div>
              <p>Conectando con la naturaleza...</p>
            </div>
          </div>
        ) : (
          <>
            {view === 'home' && <HomeView products={products} config={config} onProductClick={goProduct} onViewCatalog={() => setView('catalog')} />}
            {view === 'catalog' && <CatalogView products={products} onProductClick={goProduct} onAddToCart={addToCart} />}
            {view === 'product' && activeProduct && <ProductDetail product={activeProduct} onAddToCart={addToCart} />}
            {view === 'cart' && <CartView cart={cart} onUpdate={updateCartQty} onRemove={removeFromCart} onCheckout={() => setView('checkout')} />}
            {view === 'checkout' && <CheckoutView cart={cart} config={config} onBack={() => setView('cart')} onClear={clearCart} />}
            {view === 'admin' && <AdminPanel user={user} products={products} config={config} />}
            {view === 'legal' && <LegalView type={activeLegal} config={config} />}
          </>
        )}
      </main>

      {/* Footer */}
      <footer className="bg-stone-900 text-stone-400 py-12 text-sm">
        <div className="max-w-7xl mx-auto px-4 grid grid-cols-1 md:grid-cols-4 gap-8">
          <div>
            <h3 className="text-white font-bold text-lg mb-4 flex items-center gap-2"><Leaf size={16}/> NaturalezaViva</h3>
            <p>Bienestar natural para una vida equilibrada. Productos seleccionados con rigor científico y amor por la naturaleza.</p>
          </div>
          <div>
            <h4 className="text-white font-bold mb-4">Legal</h4>
            <ul className="space-y-2">
              <li onClick={() => goLegal('terms')} className="cursor-pointer hover:text-white">Términos y Condiciones</li>
              <li onClick={() => goLegal('privacy')} className="cursor-pointer hover:text-white">Política de Privacidad</li>
              <li onClick={() => goLegal('cookies')} className="cursor-pointer hover:text-white">Política de Cookies</li>
            </ul>
          </div>
          <div>
            <h4 className="text-white font-bold mb-4">Ayuda</h4>
            <ul className="space-y-2">
              <li onClick={() => goLegal('shipping')} className="cursor-pointer hover:text-white">Envíos y Entregas</li>
              <li onClick={() => goLegal('returns')} className="cursor-pointer hover:text-white">Cambios y Devoluciones</li>
              <li onClick={() => goLegal('faq')} className="cursor-pointer hover:text-white">FAQ</li>
            </ul>
          </div>
          <div>
            <h4 className="text-white font-bold mb-4">Contacto</h4>
            <ul className="space-y-2">
              <li className="flex items-center gap-2"><Phone size={14}/> {config.whatsapp}</li>
              <li className="flex items-center gap-2"><Mail size={14}/> {config.email}</li>
              <li className="flex items-center gap-2"><MapPin size={14}/> {config.address}</li>
            </ul>
            <div className="mt-4 pt-4 border-t border-stone-800 flex justify-between items-center">
              <button onClick={() => setView('admin')} className="text-stone-600 hover:text-stone-300 flex items-center gap-1 text-xs">
                <Lock size={10} /> Admin
              </button>
            </div>
          </div>
        </div>
      </footer>
      
      {/* Cookie Banner */}
      <CookieBanner onPrivacy={() => goLegal('privacy')} />
      
      {/* WhatsApp Float */}
      <a href={`https://wa.me/${config.whatsapp}`} target="_blank" rel="noreferrer" className="fixed bottom-6 right-6 bg-green-500 text-white p-4 rounded-full shadow-lg hover:bg-green-600 transition-all z-40">
        <Phone size={24} fill="white" />
      </a>
    </div>
  );
}

// --- SUB-VIEWS ---

const HomeView = ({ products, config, onProductClick, onViewCatalog }: any) => {
  const bestsellers = products.filter((p: Product) => p.isBestseller && p.active).slice(0, 4);
  const newArrivals = products.filter((p: Product) => p.isNew && p.active).slice(0, 4);

  return (
    <>
      <div className="relative bg-stone-900 h-[500px] flex items-center overflow-hidden">
        <img src={config.heroImage} className="absolute inset-0 w-full h-full object-cover opacity-60" alt="Hero" />
        <div className="relative max-w-7xl mx-auto px-4 w-full">
          <div className="max-w-2xl text-white">
            <h1 className="text-5xl font-bold mb-6 leading-tight">{config.heroTitle}</h1>
            <p className="text-xl mb-8 text-stone-100">{config.heroSubtitle}</p>
            <button onClick={onViewCatalog} className="bg-emerald-600 hover:bg-emerald-700 text-white px-8 py-4 rounded-md font-bold transition-all flex items-center gap-2">
              Ver Catálogo <ArrowRight size={20} />
            </button>
          </div>
        </div>
      </div>

      <div className="max-w-7xl mx-auto px-4 py-16">
        <h2 className="text-3xl font-bold text-center mb-12 text-stone-800">Lo Más Vendido</h2>
        <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8">
          {bestsellers.map((p: Product) => (
            <ProductCard key={p.id} product={p} onClick={() => onProductClick(p)} />
          ))}
        </div>
      </div>

      <div className="bg-emerald-900 text-white py-16">
        <div className="max-w-7xl mx-auto px-4 grid grid-cols-1 md:grid-cols-3 gap-8 text-center">
          <div className="p-6">
            <ShieldCheck className="w-12 h-12 mx-auto mb-4 text-emerald-400" />
            <h3 className="text-xl font-bold mb-2">Calidad Garantizada</h3>
            <p className="text-emerald-200">Productos testeados y certificados.</p>
          </div>
          <div className="p-6">
            <Truck className="w-12 h-12 mx-auto mb-4 text-emerald-400" />
            <h3 className="text-xl font-bold mb-2">Envíos Rápidos</h3>
            <p className="text-emerald-200">Entrega en 24-48 horas.</p>
          </div>
          <div className="p-6">
            <Leaf className="w-12 h-12 mx-auto mb-4 text-emerald-400" />
            <h3 className="text-xl font-bold mb-2">100% Natural</h3>
            <p className="text-emerald-200">Ingredientes de origen ético.</p>
          </div>
        </div>
      </div>
    </>
  );
};

const CatalogView = ({ products, onProductClick, onAddToCart }: any) => {
  const [searchTerm, setSearchTerm] = useState('');
  const [category, setCategory] = useState('Todos');
  const [sort, setSort] = useState('default');

  const categories = ['Todos', ...Array.from(new Set(products.map((p: Product) => p.category)))];

  const filtered = products
    .filter((p: Product) => p.active)
    .filter((p: Product) => p.name.toLowerCase().includes(searchTerm.toLowerCase()) || category === 'Todos' || p.category === category)
    .sort((a: Product, b: Product) => {
      if (sort === 'low') return a.price - b.price;
      if (sort === 'high') return b.price - a.price;
      if (sort === 'az') return a.name.localeCompare(b.name);
      return 0;
    });

  return (
    <div className="max-w-7xl mx-auto px-4 py-8">
      <div className="flex flex-col md:flex-row justify-between items-center mb-8 gap-4">
        <h1 className="text-3xl font-bold text-stone-900">Catálogo</h1>
        <div className="flex flex-col sm:flex-row gap-4 w-full md:w-auto">
          <div className="relative">
            <input 
              type="text" 
              placeholder="Buscar..." 
              className="pl-10 pr-4 py-2 border rounded-md w-full focus:ring-2 focus:ring-emerald-500 outline-none"
              value={searchTerm}
              onChange={(e) => setSearchTerm(e.target.value)}
            />
            <Search className="absolute left-3 top-2.5 text-stone-400 w-4 h-4" />
          </div>
          <select value={sort} onChange={(e) => setSort(e.target.value)} className="border rounded-md px-4 py-2 bg-white">
            <option value="default">Relevancia</option>
            <option value="low">Precio: Menor a Mayor</option>
            <option value="high">Precio: Mayor a Menor</option>
            <option value="az">A-Z</option>
          </select>
        </div>
      </div>

      <div className="flex flex-col lg:flex-row gap-8">
        {/* Filters */}
        <div className="w-full lg:w-64 flex-shrink-0">
          <h3 className="font-bold mb-4 text-lg">Categorías</h3>
          <div className="space-y-2">
            {categories.map((c: any) => (
              <button 
                key={c}
                onClick={() => setCategory(c)}
                className={`block w-full text-left px-3 py-2 rounded-md transition-colors ${category === c ? 'bg-emerald-100 text-emerald-800 font-medium' : 'hover:bg-stone-100'}`}
              >
                {c}
              </button>
            ))}
          </div>
        </div>

        {/* Grid */}
        <div className="flex-1 grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
          {filtered.map((p: Product) => (
            <ProductCard 
              key={p.id} 
              product={p} 
              onClick={() => onProductClick(p)} 
              showAdd 
              onAdd={() => onAddToCart(p)}
            />
          ))}
        </div>
      </div>
    </div>
  );
};

const ProductCard = ({ product, onClick, showAdd, onAdd }: any) => (
  <div className="group bg-white rounded-lg shadow-sm hover:shadow-md transition-shadow border border-stone-100 overflow-hidden flex flex-col">
    <div className="relative h-64 overflow-hidden cursor-pointer" onClick={onClick}>
      <img src={product.image} alt={product.name} className="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500" />
      {product.isNew && <span className="absolute top-2 left-2 bg-emerald-600 text-white text-xs font-bold px-2 py-1 rounded">NUEVO</span>}
      {product.isBestseller && <span className="absolute top-2 right-2 bg-amber-400 text-white text-xs font-bold px-2 py-1 rounded">TOP</span>}
    </div>
    <div className="p-4 flex-1 flex flex-col">
      <p className="text-xs text-stone-500 mb-1">{product.category}</p>
      <h3 className="font-bold text-lg mb-1 cursor-pointer hover:text-emerald-600" onClick={onClick}>{product.name}</h3>
      <p className="text-stone-600 text-sm line-clamp-2 mb-4 flex-1">{product.description}</p>
      
      <div className="mt-auto flex items-center justify-between">
        <span className="text-xl font-bold text-stone-900">{formatCurrency(product.price)}</span>
        {showAdd ? (
          <button 
            onClick={(e) => { e.stopPropagation(); onAdd(); }}
            className="bg-stone-900 text-white p-2 rounded-full hover:bg-emerald-600 transition-colors"
          >
            <Plus size={20} />
          </button>
        ) : (
          <button onClick={onClick} className="text-sm font-medium text-emerald-600 hover:underline">Ver detalle</button>
        )}
      </div>
    </div>
  </div>
);

const ProductDetail = ({ product, onAddToCart }: any) => {
  const [qty, setQty] = useState(1);

  return (
    <div className="max-w-7xl mx-auto px-4 py-12">
      <div className="grid grid-cols-1 md:grid-cols-2 gap-12">
        <div className="bg-white rounded-2xl overflow-hidden shadow-sm border border-stone-100">
          <img src={product.image} alt={product.name} className="w-full h-full object-cover" />
        </div>
        <div>
          <span className="text-emerald-600 font-medium">{product.category}</span>
          <h1 className="text-4xl font-bold text-stone-900 mt-2 mb-4">{product.name}</h1>
          <div className="flex items-end gap-4 mb-6">
            <span className="text-3xl font-bold text-stone-900">{formatCurrency(product.price)}</span>
            <span className="text-stone-500 text-sm mb-1">+ Envío calculado al final</span>
          </div>
          
          <p className="text-lg text-stone-600 mb-8 leading-relaxed">{product.description}</p>

          <div className="flex items-center gap-4 mb-8">
            <div className="flex items-center border border-stone-300 rounded-md">
              <button onClick={() => setQty(Math.max(1, qty - 1))} className="px-3 py-2 hover:bg-stone-100">-</button>
              <span className="px-3 font-medium">{qty}</span>
              <button onClick={() => setQty(qty + 1)} className="px-3 py-2 hover:bg-stone-100">+</button>
            </div>
            <button 
              onClick={() => onAddToCart(product, qty)}
              className="flex-1 bg-emerald-600 hover:bg-emerald-700 text-white py-3 px-6 rounded-md font-bold transition-colors"
            >
              Agregar al Carrito
            </button>
          </div>

          <div className="space-y-6 border-t border-stone-200 pt-6">
            <div>
              <h3 className="font-bold text-lg mb-2">Beneficios</h3>
              <ul className="list-disc pl-5 space-y-1 text-stone-600">
                {product.benefits && product.benefits.map((b: string, i: number) => <li key={i}>{b}</li>)}
              </ul>
            </div>
            <div className="grid grid-cols-2 gap-4">
              <div>
                <h3 className="font-bold mb-1">Modo de uso</h3>
                <p className="text-sm text-stone-600">{product.usage}</p>
              </div>
              <div>
                <h3 className="font-bold mb-1">Ingredientes</h3>
                <p className="text-sm text-stone-600">{product.ingredients}</p>
              </div>
            </div>
            {product.warnings && (
              <div className="bg-amber-50 p-4 rounded-md text-amber-800 text-sm flex gap-2">
                <AlertCircle size={16} className="flex-shrink-0 mt-0.5" />
                <p><span className="font-bold">Advertencia:</span> {product.warnings}</p>
              </div>
            )}
          </div>
        </div>
      </div>
    </div>
  );
};

const CartView = ({ cart, onUpdate, onRemove, onCheckout }: any) => {
  const total = cart.reduce((acc: number, item: any) => acc + (item.price * item.quantity), 0);

  if (cart.length === 0) return (
    <div className="max-w-4xl mx-auto px-4 py-24 text-center">
      <ShoppingCart className="w-16 h-16 mx-auto text-stone-300 mb-4" />
      <h2 className="text-2xl font-bold text-stone-900 mb-2">Tu carrito está vacío</h2>
      <p className="text-stone-500 mb-8">Parece que aún no has agregado productos de bienestar.</p>
      <button onClick={() => window.location.reload()} className="text-emerald-600 font-bold hover:underline">Volver a la tienda</button>
    </div>
  );

  return (
    <div className="max-w-4xl mx-auto px-4 py-12">
      <h1 className="text-3xl font-bold mb-8">Carrito de Compras</h1>
      <div className="bg-white rounded-lg shadow-sm border border-stone-200 overflow-hidden">
        {cart.map((item: any) => (
          <div key={item.id} className="flex flex-col sm:flex-row items-center gap-4 p-6 border-b border-stone-100 last:border-0">
            <img src={item.image} className="w-20 h-20 object-cover rounded-md bg-stone-100" />
            <div className="flex-1 text-center sm:text-left">
              <h3 className="font-bold text-lg">{item.name}</h3>
              <p className="text-stone-500 text-sm">{formatCurrency(item.price)} unidad</p>
            </div>
            <div className="flex items-center gap-4">
              <div className="flex items-center border rounded-md">
                <button onClick={() => onUpdate(item.id, -1)} className="px-2 py-1 hover:bg-stone-100">-</button>
                <span className="w-8 text-center text-sm">{item.quantity}</span>
                <button onClick={() => onUpdate(item.id, 1)} className="px-2 py-1 hover:bg-stone-100">+</button>
              </div>
              <p className="font-bold w-20 text-right">{formatCurrency(item.price * item.quantity)}</p>
              <button onClick={() => onRemove(item.id)} className="text-red-400 hover:text-red-600"><Trash2 size={18} /></button>
            </div>
          </div>
        ))}
        <div className="bg-stone-50 p-6 flex flex-col sm:flex-row justify-between items-center gap-4">
          <div className="text-sm text-stone-500">
            Los gastos de envío se calculan en el siguiente paso.
          </div>
          <div className="text-right">
            <p className="text-stone-500 mb-1">Subtotal</p>
            <p className="text-3xl font-bold text-stone-900">{formatCurrency(total)}</p>
          </div>
        </div>
      </div>
      <div className="mt-8 flex justify-end">
        <button 
          onClick={onCheckout}
          className="bg-emerald-600 hover:bg-emerald-700 text-white px-8 py-4 rounded-md font-bold text-lg shadow-lg hover:shadow-xl transition-all"
        >
          Proceder al Pago
        </button>
      </div>
    </div>
  );
};

const CheckoutView = ({ cart, config, onBack, onClear }: any) => {
  const [form, setForm] = useState({ name: '', phone: '', city: '', address: '', notes: '' });
  const [accepted, setAccepted] = useState(false);
  const total = cart.reduce((acc: number, item: any) => acc + (item.price * item.quantity), 0);

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    if (!accepted) return alert("Debes aceptar los términos y condiciones.");
    
    // Save order to DB (Optional but requested)
    addDoc(collection(db, 'artifacts', appId, 'public', 'data', 'orders'), {
      items: cart,
      total,
      customer: form,
      status: 'pending',
      date: serverTimestamp()
    });

    // WhatsApp construction
    const itemsList = cart.map((i: any) => `• ${i.quantity}x ${i.name} ($${i.price * i.quantity})`).join('%0A');
    const msg = `*NUEVO PEDIDO WEB*%0A%0A*Cliente:* ${form.name}%0A*Ciudad:* ${form.city}%0A*Dirección:* ${form.address}%0A*Tel:* ${form.phone}%0A%0A*Pedido:*%0A${itemsList}%0A%0A*Total a Pagar:* ${formatCurrency(total)}%0A%0A*Notas:* ${form.notes}`;
    
    window.open(`https://wa.me/${config.whatsapp}?text=${msg}`, '_blank');
    onClear();
  };

  return (
    <div className="max-w-3xl mx-auto px-4 py-12">
      <button onClick={onBack} className="mb-8 text-stone-500 hover:text-stone-800 flex items-center gap-1">← Volver al carrito</button>
      <div className="bg-white p-8 rounded-xl shadow-lg border border-stone-200">
        <h2 className="text-2xl font-bold mb-6">Finalizar Compra</h2>
        
        <div className="bg-blue-50 text-blue-800 p-4 rounded-md mb-8 flex gap-3">
          <CheckCircle className="flex-shrink-0" />
          <p className="text-sm">El pago y la entrega se coordinan directamente por WhatsApp. Al enviar este formulario, serás redirigido para confirmar tu pedido con un asesor.</p>
        </div>

        <form onSubmit={handleSubmit} className="space-y-6">
          <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
            <div>
              <label className="block text-sm font-medium text-stone-700 mb-1">Nombre Completo</label>
              <input required className="w-full border rounded-md px-4 py-2" value={form.name} onChange={e => setForm({...form, name: e.target.value})} />
            </div>
            <div>
              <label className="block text-sm font-medium text-stone-700 mb-1">Teléfono</label>
              <input required type="tel" className="w-full border rounded-md px-4 py-2" value={form.phone} onChange={e => setForm({...form, phone: e.target.value})} />
            </div>
          </div>
          <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
            <div>
              <label className="block text-sm font-medium text-stone-700 mb-1">Ciudad</label>
              <input required className="w-full border rounded-md px-4 py-2" value={form.city} onChange={e => setForm({...form, city: e.target.value})} />
            </div>
            <div>
              <label className="block text-sm font-medium text-stone-700 mb-1">Dirección (Opcional)</label>
              <input className="w-full border rounded-md px-4 py-2" value={form.address} onChange={e => setForm({...form, address: e.target.value})} />
            </div>
          </div>
          <div>
            <label className="block text-sm font-medium text-stone-700 mb-1">Notas del pedido</label>
            <textarea className="w-full border rounded-md px-4 py-2 h-24" value={form.notes} onChange={e => setForm({...form, notes: e.target.value})} placeholder="Instrucciones especiales, alergias, horario de entrega..." />
          </div>

          <div className="border-t pt-6">
             <label className="flex items-center gap-3 cursor-pointer">
               <input type="checkbox" required checked={accepted} onChange={e => setAccepted(e.target.checked)} className="w-5 h-5 text-emerald-600 rounded" />
               <span className="text-sm text-stone-600">He leído y acepto la <span className="underline">Política de Privacidad</span> y los <span className="underline">Términos del Servicio</span>.</span>
             </label>
          </div>

          <button type="submit" className="w-full bg-emerald-600 hover:bg-emerald-700 text-white font-bold py-4 rounded-md shadow-lg transition-all flex justify-center items-center gap-2">
            <img src="https://upload.wikimedia.org/wikipedia/commons/6/6b/WhatsApp.svg" className="w-6 h-6 invert brightness-0" />
            Completar pedido en WhatsApp
          </button>
        </form>
      </div>
    </div>
  );
};

const LegalView = ({ type, config }: any) => {
  const content = {
    terms: { title: "Términos y Condiciones", body: config.terms },
    privacy: { title: "Política de Privacidad", body: config.privacy },
    cookies: { title: "Política de Cookies", body: "Utilizamos cookies para mejorar la experiencia..." },
    shipping: { title: "Envíos y Entregas", body: config.shipping },
    returns: { title: "Cambios y Devoluciones", body: config.returns },
    faq: { title: "Preguntas Frecuentes", body: "Pregunta 1: ... Respuesta: ..." },
    about: { title: "Sobre Nosotros", body: config.heroSubtitle }
  }[type] || { title: "Página Legal", body: "Contenido no encontrado." };

  return (
    <div className="max-w-4xl mx-auto px-4 py-16">
      <h1 className="text-3xl font-bold mb-8 text-stone-900">{content.title}</h1>
      <div className="prose prose-stone max-w-none whitespace-pre-wrap">
        {content.body}
      </div>
    </div>
  );
};

// --- ADMIN PANEL ---

const AdminPanel = ({ user, products, config }: any) => {
  const [tab, setTab] = useState<'products' | 'orders' | 'settings'>('products');
  const [email, setEmail] = useState('');
  const [pass, setPass] = useState('');
  const [isLogin, setIsLogin] = useState(true); // Toggle Login/Register for demo
  const [editingProd, setEditingProd] = useState<Product | null>(null);
  const [orders, setOrders] = useState<any[]>([]);

  // Config Edit State
  const [cfgForm, setCfgForm] = useState(config);

  useEffect(() => {
    // Only fetch orders if user is authenticated AND not anonymous (meaning, a real admin)
    // Note: In a real app, you'd check custom claims or a user role in DB.
    // For this demo, we assume if you logged in with email/pass (isAnonymous=false), you are admin.
    if (user && !user.isAnonymous) {
      const ordersRef = collection(db, 'artifacts', appId, 'public', 'data', 'orders');
      const q = query(ordersRef, orderBy('date', 'desc'));
      const unsub = onSnapshot(q, (snap) => {
        setOrders(snap.docs.map(d => ({ id: d.id, ...d.data() })));
      });
      return () => unsub();
    }
  }, [user]);

  const handleLogin = async (e: React.FormEvent) => {
    e.preventDefault();
    try {
      await signInWithEmailAndPassword(auth, email, pass);
    } catch (err: any) { alert("Error: " + err.message); }
  };
  
  const handleRegister = async (e: React.FormEvent) => {
      e.preventDefault();
      try {
          await createUserWithEmailAndPassword(auth, email, pass);
      } catch(err: any) { alert("Error: " + err.message); }
  }

  const handleSeed = async () => {
    if (!confirm("¿Cargar 19 productos de ejemplo?")) return;
    const batch = [];
    const productsRef = collection(db, 'artifacts', appId, 'public', 'data', 'products');
    for (const p of SEED_PRODUCTS) {
      await addDoc(productsRef, p);
    }
    alert("Productos cargados.");
  };

  const handleSaveProduct = async (e: React.FormEvent) => {
    e.preventDefault();
    if (!editingProd) return;
    
    // Arrays handling for benefits
    const dataToSave = {
        ...editingProd,
        benefits: typeof editingProd.benefits === 'string' ? (editingProd.benefits as string).split(',').map((s: string) => s.trim()) : editingProd.benefits,
        price: Number(editingProd.price)
    };

    if (editingProd.id) {
        // Update
        const docRef = doc(db, 'artifacts', appId, 'public', 'data', 'products', editingProd.id);
        await updateDoc(docRef, dataToSave);
    } else {
        // Create
        await addDoc(collection(db, 'artifacts', appId, 'public', 'data', 'products'), dataToSave);
    }
    setEditingProd(null);
  };

  const handleDeleteProduct = async (id: string) => {
      if(confirm("¿Seguro que deseas eliminar este producto?")) {
          await deleteDoc(doc(db, 'artifacts', appId, 'public', 'data', 'products', id));
      }
  }

  const handleSaveConfig = async (e: React.FormEvent) => {
      e.preventDefault();
      const docRef = doc(db, 'artifacts', appId, 'public', 'data', 'config', 'site_settings');
      await setDoc(docRef, cfgForm);
      alert("Configuración guardada");
  }

  // Show login if no user OR if user is anonymous (guest)
  if (!user || user.isAnonymous) {
    return (
      <div className="flex items-center justify-center min-h-[600px] bg-stone-100">
        <div className="bg-white p-8 rounded-xl shadow-md w-full max-w-md">
          <div className="flex justify-center mb-6 bg-emerald-100 w-16 h-16 rounded-full items-center mx-auto text-emerald-600">
            <Lock size={32} />
          </div>
          <h2 className="text-2xl font-bold text-center mb-6">Acceso Administrativo</h2>
          <form onSubmit={isLogin ? handleLogin : handleRegister} className="space-y-4">
            <input type="email" placeholder="Email" className="w-full border p-3 rounded" value={email} onChange={e => setEmail(e.target.value)} />
            <input type="password" placeholder="Contraseña" className="w-full border p-3 rounded" value={pass} onChange={e => setPass(e.target.value)} />
            <button type="submit" className="w-full bg-stone-900 text-white py-3 rounded hover:bg-stone-800 font-bold">{isLogin ? 'Iniciar Sesión' : 'Registrar Admin'}</button>
          </form>
          <button onClick={() => setIsLogin(!isLogin)} className="w-full text-center text-xs mt-4 text-stone-400 hover:text-stone-600">
              {isLogin ? '¿Crear cuenta demo?' : '¿Ya tienes cuenta?'}
          </button>
        </div>
      </div>
    );
  }

  return (
    <div className="flex h-screen bg-stone-100 overflow-hidden">
      {/* Sidebar */}
      <div className="w-64 bg-white shadow-md z-10 flex flex-col">
        <div className="p-6 border-b">
          <h2 className="font-bold text-xl flex items-center gap-2"><LayoutDashboard className="text-emerald-600"/> Panel CMS</h2>
          <p className="text-xs text-stone-400 mt-1">{user.email}</p>
        </div>
        <nav className="flex-1 p-4 space-y-2">
          <button onClick={() => setTab('products')} className={`w-full flex items-center gap-3 px-4 py-3 rounded-md ${tab === 'products' ? 'bg-emerald-50 text-emerald-700 font-bold' : 'text-stone-600 hover:bg-stone-50'}`}>
            <Package size={18}/> Productos
          </button>
          <button onClick={() => setTab('orders')} className={`w-full flex items-center gap-3 px-4 py-3 rounded-md ${tab === 'orders' ? 'bg-emerald-50 text-emerald-700 font-bold' : 'text-stone-600 hover:bg-stone-50'}`}>
            <Truck size={18}/> Pedidos
          </button>
          <button onClick={() => setTab('settings')} className={`w-full flex items-center gap-3 px-4 py-3 rounded-md ${tab === 'settings' ? 'bg-emerald-50 text-emerald-700 font-bold' : 'text-stone-600 hover:bg-stone-50'}`}>
            <Settings size={18}/> Contenido y Legal
          </button>
        </nav>
        <div className="p-4 border-t">
          <button onClick={() => signOut(auth)} className="w-full flex items-center gap-2 text-red-500 hover:bg-red-50 px-4 py-2 rounded">
            <LogOut size={18}/> Cerrar Sesión
          </button>
        </div>
      </div>

      {/* Main Panel Content */}
      <div className="flex-1 overflow-auto p-8">
        
        {/* Products Tab */}
        {tab === 'products' && (
          <div>
            <div className="flex justify-between items-center mb-6">
              <h2 className="text-2xl font-bold">Inventario ({products.length})</h2>
              <div className="flex gap-2">
                {products.length === 0 && (
                    <button onClick={handleSeed} className="bg-amber-500 text-white px-4 py-2 rounded hover:bg-amber-600">Inicializar Base de Datos</button>
                )}
                <button onClick={() => setEditingProd({} as Product)} className="bg-emerald-600 text-white px-4 py-2 rounded hover:bg-emerald-700 flex items-center gap-2"><Plus size={16}/> Nuevo Producto</button>
              </div>
            </div>

            {editingProd ? (
              <div className="bg-white p-6 rounded-lg shadow max-w-3xl">
                <div className="flex justify-between mb-4">
                    <h3 className="font-bold text-lg">{editingProd.id ? 'Editar Producto' : 'Crear Producto'}</h3>
                    <button onClick={() => setEditingProd(null)}><X /></button>
                </div>
                <form onSubmit={handleSaveProduct} className="grid grid-cols-1 md:grid-cols-2 gap-4">
                    <input className="border p-2 rounded" placeholder="Nombre" value={editingProd.name || ''} onChange={e => setEditingProd({...editingProd, name: e.target.value})} required />
                    <input className="border p-2 rounded" type="number" placeholder="Precio" value={editingProd.price || ''} onChange={e => setEditingProd({...editingProd, price: e.target.value})} required />
                    <input className="border p-2 rounded" placeholder="Categoría" value={editingProd.category || ''} onChange={e => setEditingProd({...editingProd, category: e.target.value})} required />
                    <input className="border p-2 rounded" placeholder="URL Imagen" value={editingProd.image || ''} onChange={e => setEditingProd({...editingProd, image: e.target.value})} />
                    <textarea className="border p-2 rounded col-span-2" placeholder="Descripción" value={editingProd.description || ''} onChange={e => setEditingProd({...editingProd, description: e.target.value})} required />
                    <textarea className="border p-2 rounded col-span-2" placeholder="Beneficios (separar por coma)" value={editingProd.benefits || ''} onChange={e => setEditingProd({...editingProd, benefits: e.target.value})} />
                    
                    <div className="col-span-2 flex gap-4">
                        <label className="flex items-center gap-2"><input type="checkbox" checked={editingProd.isNew || false} onChange={e => setEditingProd({...editingProd, isNew: e.target.checked})} /> Nuevo</label>
                        <label className="flex items-center gap-2"><input type="checkbox" checked={editingProd.isBestseller || false} onChange={e => setEditingProd({...editingProd, isBestseller: e.target.checked})} /> Más Vendido</label>
                        <label className="flex items-center gap-2"><input type="checkbox" checked={editingProd.active !== false} onChange={e => setEditingProd({...editingProd, active: e.target.checked})} /> Activo</label>
                    </div>

                    <button type="submit" className="bg-emerald-600 text-white px-4 py-2 rounded col-span-2 mt-4 font-bold">Guardar Producto</button>
                </form>
              </div>
            ) : (
                <div className="bg-white rounded-lg shadow overflow-hidden">
                <table className="w-full text-left border-collapse">
                    <thead className="bg-stone-50 border-b">
                    <tr>
                        <th className="p-4">Producto</th>
                        <th className="p-4">Categoría</th>
                        <th className="p-4">Precio</th>
                        <th className="p-4">Estado</th>
                        <th className="p-4 text-right">Acciones</th>
                    </tr>
                    </thead>
                    <tbody>
                    {products.map((p: Product) => (
                        <tr key={p.id} className="border-b hover:bg-stone-50">
                        <td className="p-4 font-medium">{p.name}</td>
                        <td className="p-4 text-stone-500">{p.category}</td>
                        <td className="p-4">{formatCurrency(p.price)}</td>
                        <td className="p-4">
                            {p.active ? <span className="bg-green-100 text-green-800 px-2 py-1 rounded-full text-xs">Activo</span> : <span className="bg-red-100 text-red-800 px-2 py-1 rounded-full text-xs">Inactivo</span>}
                        </td>
                        <td className="p-4 text-right">
                            <button onClick={() => setEditingProd(p)} className="text-blue-600 hover:bg-blue-50 p-2 rounded"><Edit size={16}/></button>
                            <button onClick={() => handleDeleteProduct(p.id)} className="text-red-600 hover:bg-red-50 p-2 rounded ml-2"><Trash2 size={16}/></button>
                        </td>
                        </tr>
                    ))}
                    </tbody>
                </table>
                </div>
            )}
          </div>
        )}

        {/* Orders Tab */}
        {tab === 'orders' && (
             <div>
             <h2 className="text-2xl font-bold mb-6">Pedidos Recientes</h2>
             <div className="grid gap-4">
                 {orders.map(order => (
                     <div key={order.id} className="bg-white p-6 rounded-lg shadow-sm border border-stone-200">
                         <div className="flex justify-between mb-4 pb-4 border-b">
                             <div>
                                 <h3 className="font-bold text-lg">{order.customer.name}</h3>
                                 <p className="text-sm text-stone-500">{new Date(order.date?.seconds * 1000).toLocaleDateString()}</p>
                             </div>
                             <div className="text-right">
                                 <p className="font-bold text-xl">{formatCurrency(order.total)}</p>
                                 <span className="bg-yellow-100 text-yellow-800 text-xs px-2 py-1 rounded-full">Pendiente</span>
                             </div>
                         </div>
                         <div className="text-sm text-stone-600 mb-4">
                             <p><strong>Tel:</strong> {order.customer.phone}</p>
                             <p><strong>Dirección:</strong> {order.customer.address}, {order.customer.city}</p>
                             {order.customer.notes && <p className="mt-2 bg-stone-50 p-2 rounded"><em>"{order.customer.notes}"</em></p>}
                         </div>
                         <div className="space-y-1">
                             {order.items.map((item: any, idx: number) => (
                                 <div key={idx} className="flex justify-between text-sm">
                                     <span>{item.quantity}x {item.name}</span>
                                     <span>{formatCurrency(item.price * item.quantity)}</span>
                                 </div>
                             ))}
                         </div>
                     </div>
                 ))}
                 {orders.length === 0 && <p className="text-stone-500">No hay pedidos aún.</p>}
             </div>
           </div>
        )}

        {/* Settings Tab */}
        {tab === 'settings' && (
            <div className="max-w-4xl">
                <h2 className="text-2xl font-bold mb-6">Configuración del Sitio</h2>
                <form onSubmit={handleSaveConfig} className="bg-white p-8 rounded-lg shadow space-y-6">
                    
                    <div className="border-b pb-6">
                        <h3 className="font-bold mb-4 text-emerald-800">General y Contacto</h3>
                        <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
                            <div><label className="text-sm font-bold block mb-1">Título Hero</label><input className="w-full border p-2 rounded" value={cfgForm.heroTitle} onChange={e => setCfgForm({...cfgForm, heroTitle: e.target.value})} /></div>
                            <div><label className="text-sm font-bold block mb-1">WhatsApp (sin +)</label><input className="w-full border p-2 rounded" value={cfgForm.whatsapp} onChange={e => setCfgForm({...cfgForm, whatsapp: e.target.value})} /></div>
                            <div className="md:col-span-2"><label className="text-sm font-bold block mb-1">Subtítulo Hero</label><textarea className="w-full border p-2 rounded" value={cfgForm.heroSubtitle} onChange={e => setCfgForm({...cfgForm, heroSubtitle: e.target.value})} /></div>
                        </div>
                    </div>

                    <div>
                        <h3 className="font-bold mb-4 text-emerald-800">Textos Legales (Markdown Simple)</h3>
                        <div className="space-y-4">
                            <div><label className="text-sm font-bold block mb-1">Política de Privacidad</label><textarea className="w-full border p-2 rounded h-32 font-mono text-xs" value={cfgForm.privacy} onChange={e => setCfgForm({...cfgForm, privacy: e.target.value})} /></div>
                            <div><label className="text-sm font-bold block mb-1">Términos y Condiciones</label><textarea className="w-full border p-2 rounded h-32 font-mono text-xs" value={cfgForm.terms} onChange={e => setCfgForm({...cfgForm, terms: e.target.value})} /></div>
                            <div><label className="text-sm font-bold block mb-1">Política de Envíos</label><textarea className="w-full border p-2 rounded h-24 font-mono text-xs" value={cfgForm.shipping} onChange={e => setCfgForm({...cfgForm, shipping: e.target.value})} /></div>
                            <div><label className="text-sm font-bold block mb-1">Cambios y Devoluciones</label><textarea className="w-full border p-2 rounded h-24 font-mono text-xs" value={cfgForm.returns} onChange={e => setCfgForm({...cfgForm, returns: e.target.value})} /></div>
                        </div>
                    </div>
                    
                    <button type="submit" className="bg-stone-900 text-white px-6 py-3 rounded hover:bg-stone-800 font-bold w-full">Guardar Cambios</button>
                </form>
            </div>
        )}
      </div>
    </div>
  );
};

const CookieBanner = ({ onPrivacy }: any) => {
  const [accepted, setAccepted] = useState(false);
  useEffect(() => {
    if(localStorage.getItem('cookies_accepted')) setAccepted(true);
  }, []);

  if(accepted) return null;

  return (
    <div className="fixed bottom-0 left-0 right-0 bg-stone-900 text-white p-4 z-50 flex flex-col sm:flex-row justify-between items-center gap-4 shadow-xl">
      <div className="text-sm text-center sm:text-left">
        <p>Usamos cookies para mejorar tu experiencia. Al continuar navegando aceptas nuestra <button onClick={onPrivacy} className="underline text-emerald-400">Política de Privacidad</button>.</p>
      </div>
      <div className="flex gap-4">
        <button onClick={() => { setAccepted(true); localStorage.setItem('cookies_accepted', 'true'); }} className="bg-emerald-600 hover:bg-emerald-700 px-6 py-2 rounded-md font-bold text-sm">Aceptar</button>
      </div>
    </div>
  );
};
