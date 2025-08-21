# Demo-App

A React Native Expo e-commerce app with TypeScript, featuring product listing, search, filtering, and cart functionality.

## 🚀 Features

### Core Features
- **Product Listing** - Browse products from FakeStore API
- **Product Details** - View detailed product information
- **Search & Filter** - Search by name/category and filter by price/rating
- **Shopping Cart** - Add items, manage quantities, and checkout
- **Pagination** - Load 10 products at a time with infinite scroll

### Advanced Features
- **Real-time Search** - Instant search by product name or category
- **Advanced Filtering** - Filter by price range, minimum rating, and category
- **Cart Management** - Add/remove items, update quantities, clear cart
- **Responsive Design** - Works on both iOS and Android
- **TypeScript** - Full type safety throughout the app

## 🛠️ Technology Stack

- **React Native** 0.79.5
- **Expo** 53.0.20
- **TypeScript** 5.8.3
- **React Navigation** - For screen navigation
- **FakeStore API** - For product data

## 📱 Screens

1. **Product List Screen** - Main product browsing with search and filters
2. **Product Detail Screen** - Detailed product view with add to cart
3. **Cart Screen** - Shopping cart management and checkout

## 🏗️ Project Structure

```
src/
├── components/          # Reusable UI components
│   ├── ProductCard.tsx
│   ├── SearchBar.tsx
│   └── FilterModal.tsx
├── context/            # React Context for state management
│   └── CartContext.tsx
├── navigation/         # Navigation setup
│   └── AppNavigator.tsx
├── screens/           # App screens
│   ├── ProductListScreen.tsx
│   ├── ProductDetailScreen.tsx
│   └── CartScreen.tsx
├── services/          # API services
│   └── api.ts
└── types/             # TypeScript type definitions
    └── index.ts
```

## 🚀 Getting Started

### Prerequisites

- Node.js (version 18 or higher)
- npm or yarn
- Expo CLI (optional, but recommended)

### Installation

The project is already set up with all dependencies installed. If you need to reinstall:

```bash
npm install
```

### Running the App

You can run the app on different platforms:

#### iOS Simulator
```bash
npm run ios
```

#### Android Emulator
```bash
npm run android
```

#### Web Browser
```bash
npm run web
```

#### Development Server
```bash
npm start
```
This will start the Expo development server and show a QR code that you can scan with the Expo Go app on your phone.

## 📋 API Integration

The app integrates with the [FakeStore API](https://fakestoreapi.com/) to fetch:
- Product listings with pagination
- Product details
- Categories
- Product images and information

## 🎯 Key Features Explained

### Product Listing
- Displays products in a 2-column grid
- Loads 10 products at a time
- Infinite scroll for loading more products
- Pull-to-refresh functionality

### Search & Filtering
- **Search**: Real-time search by product name or category
- **Price Range**: Filter products by price ranges (Under $10, $10-$25, etc.)
- **Rating**: Filter by minimum star rating (1-5 stars)
- **Category**: Filter by specific product categories

### Shopping Cart
- Add products to cart from listing or detail screens
- Manage quantities in cart
- Remove items with confirmation
- View cart total and item count
- Checkout functionality

### Navigation
- Stack navigation between screens
- Back navigation support
- Cart badge showing item count

## 🎨 UI/UX Features

- **Modern Design** - Clean, card-based layout
- **Responsive** - Adapts to different screen sizes
- **Loading States** - Proper loading indicators
- **Error Handling** - User-friendly error messages
- **Empty States** - Helpful messages when no data is available

## 🔧 Development

### TypeScript
The project uses strict TypeScript configuration for better development experience and type safety.

### State Management
Uses React Context for cart state management across the app.

### Component Architecture
- Reusable components for common UI elements
- Screen-specific components for complex layouts
- Proper separation of concerns

## 📱 Platform Support

- ✅ iOS (Simulator & Device)
- ✅ Android (Emulator & Device)
- ✅ Web Browser

## 🚀 Next Steps

1. **Add Authentication** - User login/signup
2. **Payment Integration** - Real payment processing
3. **User Reviews** - Product review system
4. **Wishlist** - Save favorite products
5. **Order History** - Track past purchases
6. **Push Notifications** - Order updates and promotions

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is open source and available under the MIT License.

---

Happy coding! 🚀
