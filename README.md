<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>SwagpeaceSneakers — Premium Streetwear & Sneakers</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800;900&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
  <style>
    :root {
      --primary: #000000;
      --secondary: #ff3a3a;
      --accent: #4a6fff;
      --light: #ffffff;
      --dark: #111111;
      --gray-50: #f8f9fa;
      --gray-100: #f1f3f5;
      --gray-200: #e9ecef;
      --gray-300: #dee2e6;
      --gray-400: #adb5bd;
      --gray-500: #868e96;
      --gray-600: #495057;
      --gray-700: #343a40;
      --gray-800: #212529;
      --success: #20c997;
      --warning: #ffc107;
      --danger: #ff4757;
      --shadow-sm: 0 2px 8px rgba(0,0,0,0.04);
      --shadow-md: 0 6px 20px rgba(0,0,0,0.08);
      --shadow-lg: 0 12px 40px rgba(0,0,0,0.12);
      --radius-sm: 8px;
      --radius-md: 12px;
      --radius-lg: 16px;
      --radius-xl: 24px;
      --transition: all 0.3s cubic-bezier(0.25, 0.8, 0.25, 1);
      --gradient-primary: linear-gradient(135deg, #000000 0%, #434343 100%);
      --gradient-accent: linear-gradient(135deg, #ff3a3a 0%, #ff6b6b 100%);
    }
    
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }
    
    body {
      font-family: 'Inter', sans-serif;
      background: var(--light);
      color: var(--dark);
      line-height: 1.6;
      overflow-x: hidden;
    }
    
    h1, h2, h3, h4, h5, h6 {
      font-family: 'Poppins', sans-serif;
      font-weight: 700;
      line-height: 1.2;
    }
    
    /* HEADER */
    header {
      background: var(--light);
      border-bottom: 1px solid var(--gray-200);
      position: sticky;
      top: 0;
      z-index: 1000;
      padding: 1rem 2rem;
      box-shadow: var(--shadow-sm);
      transition: var(--transition);
    }
    
    .header-container {
      max-width: 1400px;
      margin: 0 auto;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 1.5rem;
    }
    
    .brand {
      display: flex;
      align-items: center;
      gap: 12px;
      font-weight: 900;
      font-size: 1.75rem;
      letter-spacing: -0.5px;
      color: var(--primary);
      text-decoration: none;
      flex-shrink: 0;
    }
    
    .brand i {
      color: var(--secondary);
      font-size: 1.5rem;
    }
    
    .brand span {
      background: var(--gradient-primary);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
    }
    
    .nav-links {
      display: flex;
      gap: 2rem;
      align-items: center;
    }
    
    .nav-links a {
      text-decoration: none;
      color: var(--gray-700);
      font-weight: 500;
      font-size: 1rem;
      padding: 0.5rem 0;
      position: relative;
      transition: var(--transition);
    }
    
    .nav-links a:hover {
      color: var(--primary);
    }
    
    .nav-links a::after {
      content: '';
      position: absolute;
      bottom: 0;
      left: 0;
      width: 0;
      height: 2px;
      background: var(--secondary);
      transition: var(--transition);
    }
    
    .nav-links a:hover::after {
      width: 100%;
    }
    
    /* SEARCH BAR */
    .search-container {
      flex: 1;
      max-width: 400px;
      position: relative;
    }
    
    .search-input {
      width: 100%;
      padding: 0.75rem 1rem 0.75rem 3rem;
      border: 1px solid var(--gray-300);
      border-radius: 50px;
      font-family: 'Inter', sans-serif;
      font-size: 0.95rem;
      transition: var(--transition);
      background: var(--gray-50);
    }
    
    .search-input:focus {
      outline: none;
      border-color: var(--primary);
      background: var(--light);
      box-shadow: 0 0 0 3px rgba(0, 0, 0, 0.05);
    }
    
    .search-icon {
      position: absolute;
      left: 1rem;
      top: 50%;
      transform: translateY(-50%);
      color: var(--gray-500);
    }
    
    .nav-icons {
      display: flex;
      gap: 1.5rem;
      align-items: center;
      flex-shrink: 0;
    }
    
    .nav-icon-btn {
      background: none;
      border: none;
      font-size: 1.25rem;
      color: var(--gray-700);
      cursor: pointer;
      position: relative;
      transition: var(--transition);
      padding: 0.5rem;
      border-radius: var(--radius-sm);
    }
    
    .nav-icon-btn:hover {
      color: var(--primary);
      background: var(--gray-100);
    }
    
    .cart-count {
      position: absolute;
      top: -5px;
      right: -5px;
      background: var(--secondary);
      color: var(--light);
      font-size: 0.7rem;
      font-weight: 700;
      width: 20px;
      height: 20px;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    
    /* HERO */
    .hero {
      min-height: 85vh;
      background: linear-gradient(rgba(0, 0, 0, 0.85), rgba(0, 0, 0, 0.9)), 
                  url('https://images.unsplash.com/photo-1542291026-7eec264c27ff?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2070&q=80') center/cover no-repeat;
      display: flex;
      align-items: center;
      justify-content: center;
      color: var(--light);
      text-align: center;
      padding: 4rem 2rem;
      position: relative;
      overflow: hidden;
    }
    
    .hero::before {
      content: '';
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: radial-gradient(circle at 20% 50%, rgba(255, 58, 58, 0.15) 0%, transparent 50%);
    }
    
    .hero-content {
      max-width: 800px;
      z-index: 1;
      animation: fadeUp 1s ease-out;
    }
    
    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(30px); }
      to { opacity: 1; transform: translateY(0); }
    }
    
    .hero h1 {
      font-size: 3.5rem;
      margin-bottom: 1.5rem;
      line-height: 1.1;
      font-weight: 900;
    }
    
    .hero p {
      font-size: 1.25rem;
      opacity: 0.9;
      margin-bottom: 2.5rem;
      max-width: 600px;
      margin-left: auto;
      margin-right: auto;
    }
    
    .hero-btns {
      display: flex;
      gap: 1rem;
      justify-content: center;
      flex-wrap: wrap;
    }
    
    /* PROMOTER BANNER */
    .promoter-banner {
      background: linear-gradient(135deg, #4a6fff 0%, #6a8cff 100%);
      color: white;
      padding: 1rem;
      text-align: center;
      margin: 0;
    }
    
    .promoter-banner h3 {
      margin-bottom: 0.5rem;
      font-size: 1.25rem;
    }
    
    .promoter-banner p {
      margin-bottom: 1rem;
      opacity: 0.9;
    }
    
    .promo-code {
      background: rgba(255, 255, 255, 0.2);
      padding: 0.5rem 1rem;
      border-radius: 50px;
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
      font-weight: 700;
      font-size: 1.1rem;
      margin: 0.5rem 0;
    }
    
    .promo-code button {
      background: white;
      color: #4a6fff;
      border: none;
      padding: 0.25rem 0.75rem;
      border-radius: 50px;
      cursor: pointer;
      font-weight: 600;
      transition: var(--transition);
    }
    
    .promo-code button:hover {
      background: #f8f9fa;
    }
    
    /* BUTTONS */
    .btn {
      padding: 1rem 2rem;
      border-radius: var(--radius-sm);
      border: none;
      font-family: 'Poppins', sans-serif;
      font-weight: 600;
      font-size: 1rem;
      cursor: pointer;
      transition: var(--transition);
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      text-decoration: none;
    }
    
    .btn-primary {
      background: var(--gradient-primary);
      color: var(--light);
      box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
    }
    
    .btn-primary:hover {
      transform: translateY(-3px);
      box-shadow: 0 6px 20px rgba(0, 0, 0, 0.25);
    }
    
    .btn-secondary {
      background: var(--gradient-accent);
      color: var(--light);
      box-shadow: 0 4px 15px rgba(255, 58, 58, 0.3);
    }
    
    .btn-secondary:hover {
      transform: translateY(-3px);
      box-shadow: 0 6px 20px rgba(255, 58, 58, 0.4);
    }
    
    .btn-outline {
      background: transparent;
      color: var(--light);
      border: 2px solid rgba(255, 255, 255, 0.3);
    }
    
    .btn-outline:hover {
      background: rgba(255, 255, 255, 0.1);
      border-color: var(--light);
    }
    
    /* PRODUCTS SECTION */
    .container {
      max-width: 1400px;
      margin: 0 auto;
      padding: 0 2rem;
    }
    
    .section-header {
      text-align: center;
      margin: 5rem 0 3rem;
    }
    
    .section-title {
      font-size: 2.5rem;
      margin-bottom: 1rem;
      position: relative;
      display: inline-block;
    }
    
    .section-title::after {
      content: '';
      position: absolute;
      bottom: -10px;
      left: 50%;
      transform: translateX(-50%);
      width: 80px;
      height: 4px;
      background: var(--secondary);
      border-radius: 2px;
    }
    
    .section-subtitle {
      color: var(--gray-500);
      font-size: 1.125rem;
      max-width: 600px;
      margin: 0 auto;
    }
    
    /* FILTERS */
    .filters {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 3rem;
      flex-wrap: wrap;
      gap: 1.5rem;
      padding: 1.5rem;
      background: var(--gray-50);
      border-radius: var(--radius-lg);
    }
    
    .filter-categories {
      display: flex;
      gap: 0.75rem;
      flex-wrap: wrap;
    }
    
    .filter-btn {
      padding: 0.75rem 1.5rem;
      border-radius: 50px;
      background: var(--light);
      border: 1px solid var(--gray-300);
      color: var(--gray-700);
      font-weight: 500;
      cursor: pointer;
      transition: var(--transition);
    }
    
    .filter-btn:hover {
      border-color: var(--primary);
      color: var(--primary);
    }
    
    .filter-btn.active {
      background: var(--primary);
      color: var(--light);
      border-color: var(--primary);
    }
    
    .cart-summary {
      display: flex;
      align-items: center;
      gap: 1rem;
      font-weight: 600;
      background: var(--light);
      padding: 0.75rem 1.5rem;
      border-radius: 50px;
      box-shadow: var(--shadow-sm);
    }
    
    /* PRODUCT GRID */
    .products-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
      gap: 2rem;
      margin-bottom: 5rem;
    }
    
    .product-card {
      background: var(--light);
      border-radius: var(--radius-lg);
      overflow: hidden;
      box-shadow: var(--shadow-md);
      transition: var(--transition);
      position: relative;
    }
    
    .product-card:hover {
      transform: translateY(-10px);
      box-shadow: var(--shadow-lg);
    }
    
    .product-badge {
      position: absolute;
      top: 1rem;
      left: 1rem;
      background: var(--secondary);
      color: var(--light);
      padding: 0.5rem 1rem;
      border-radius: 50px;
      font-size: 0.8rem;
      font-weight: 700;
      z-index: 2;
    }
    
    .product-image {
      width: 100%;
      height: 260px;
      object-fit: cover;
      display: block;
      transition: var(--transition);
    }
    
    .product-card:hover .product-image {
      transform: scale(1.05);
    }
    
    .product-info {
      padding: 1.5rem;
    }
    
    .product-title {
      font-size: 1.25rem;
      margin-bottom: 0.5rem;
    }
    
    .product-category {
      color: var(--gray-500);
      font-size: 0.9rem;
      text-transform: uppercase;
      letter-spacing: 0.5px;
      margin-bottom: 0.75rem;
    }
    
    .product-description {
      color: var(--gray-600);
      font-size: 0.95rem;
      margin-bottom: 1rem;
      line-height: 1.5;
    }
    
    .product-price {
      display: flex;
      align-items: center;
      gap: 0.75rem;
      margin-bottom: 1.5rem;
    }
    
    .price-current {
      font-size: 1.5rem;
      font-weight: 800;
      color: var(--primary);
    }
    
    .price-original {
      font-size: 1rem;
      color: var(--gray-400);
      text-decoration: line-through;
    }
    
    .product-actions {
      display: flex;
      gap: 0.75rem;
    }
    
    .btn-add {
      flex: 1;
      padding: 0.75rem;
      background: var(--primary);
      color: var(--light);
      border: none;
      border-radius: var(--radius-sm);
      font-weight: 600;
      cursor: pointer;
      transition: var(--transition);
    }
    
    .btn-add:hover {
      background: var(--gray-800);
    }
    
    .btn-view {
      width: 44px;
      height: 44px;
      background: var(--gray-100);
      color: var(--gray-700);
      border: none;
      border-radius: var(--radius-sm);
      cursor: pointer;
      transition: var(--transition);
      display: flex;
      align-items: center;
      justify-content: center;
    }
    
    .btn-view:hover {
      background: var(--gray-200);
      color: var(--primary);
    }
    
    /* CART SIDEBAR */
    .cart-sidebar {
      position: fixed;
      top: 0;
      right: 0;
      width: 420px;
      height: 100vh;
      background: var(--light);
      box-shadow: var(--shadow-lg);
      transform: translateX(100%);
      transition: var(--transition);
      z-index: 2000;
      display: flex;
      flex-direction: column;
    }
    
    .cart-sidebar.open {
      transform: translateX(0);
    }
    
    .cart-header {
      padding: 2rem;
      border-bottom: 1px solid var(--gray-200);
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    
    .cart-close {
      background: none;
      border: none;
      font-size: 1.5rem;
      color: var(--gray-500);
      cursor: pointer;
      transition: var(--transition);
    }
    
    .cart-close:hover {
      color: var(--primary);
    }
    
    .cart-items {
      flex: 1;
      overflow-y: auto;
      padding: 1.5rem;
    }
    
    .cart-item {
      display: flex;
      gap: 1rem;
      padding: 1rem 0;
      border-bottom: 1px solid var(--gray-200);
    }
    
    .cart-item:last-child {
      border-bottom: none;
    }
    
    .cart-item-image {
      width: 80px;
      height: 80px;
      object-fit: cover;
      border-radius: var(--radius-sm);
    }
    
    .cart-item-details {
      flex: 1;
    }
    
    .cart-item-title {
      font-weight: 600;
      margin-bottom: 0.25rem;
    }
    
    .cart-item-price {
      color: var(--primary);
      font-weight: 700;
    }
    
    .cart-item-actions {
      display: flex;
      align-items: center;
      gap: 0.75rem;
      margin-top: 0.75rem;
    }
    
    .quantity-btn {
      width: 30px;
      height: 30px;
      border-radius: 50%;
      border: 1px solid var(--gray-300);
      background: var(--light);
      color: var(--gray-700);
      cursor: pointer;
      transition: var(--transition);
      display: flex;
      align-items: center;
      justify-content: center;
    }
    
    .quantity-btn:hover {
      background: var(--gray-100);
    }
    
    .quantity-display {
      font-weight: 600;
      min-width: 30px;
      text-align: center;
    }
    
    .cart-item-remove {
      margin-left: auto;
      background: none;
      border: none;
      color: var(--danger);
      cursor: pointer;
      transition: var(--transition);
    }
    
    .cart-item-remove:hover {
      transform: scale(1.1);
    }
    
    .cart-footer {
      padding: 1.5rem 2rem;
      border-top: 1px solid var(--gray-200);
      background: var(--gray-50);
    }
    
    .cart-totals {
      margin-bottom: 1.5rem;
    }
    
    .cart-total-row {
      display: flex;
      justify-content: space-between;
      margin-bottom: 0.75rem;
    }
    
    .cart-total-row.final {
      font-size: 1.25rem;
      font-weight: 700;
      margin-top: 1rem;
      padding-top: 1rem;
      border-top: 1px solid var(--gray-300);
    }
    
    .discount-row {
      color: var(--success);
      font-weight: 600;
    }
    
    /* FEATURES */
    .features {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 2rem;
      margin: 5rem 0;
    }
    
    .feature-card {
      background: var(--light);
      padding: 2.5rem 2rem;
      border-radius: var(--radius-lg);
      box-shadow: var(--shadow-md);
      text-align: center;
      transition: var(--transition);
    }
    
    .feature-card:hover {
      transform: translateY(-5px);
      box-shadow: var(--shadow-lg);
    }
    
    .feature-icon {
      width: 70px;
      height: 70px;
      background: var(--gradient-primary);
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      margin: 0 auto 1.5rem;
      color: var(--light);
      font-size: 1.75rem;
    }
    
    .feature-title {
      font-size: 1.5rem;
      margin-bottom: 1rem;
    }
    
    .feature-desc {
      color: var(--gray-600);
    }
    
    /* FOOTER */
    footer {
      background: var(--dark);
      color: var(--light);
      padding: 4rem 2rem 2rem;
      margin-top: 5rem;
    }
    
    .footer-content {
      max-width: 1400px;
      margin: 0 auto;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 3rem;
    }
    
    .footer-section h3 {
      font-size: 1.25rem;
      margin-bottom: 1.5rem;
      position: relative;
      padding-bottom: 0.75rem;
    }
    
    .footer-section h3::after {
      content: '';
      position: absolute;
      bottom: 0;
      left: 0;
      width: 40px;
      height: 3px;
      background: var(--secondary);
    }
    
    .footer-links {
      list-style: none;
    }
    
    .footer-links li {
      margin-bottom: 0.75rem;
    }
    
    .footer-links a {
      color: var(--gray-400);
      text-decoration: none;
      transition: var(--transition);
      display: flex;
      align-items: center;
      gap: 0.75rem;
    }
    
    .footer-links a:hover {
      color: var(--light);
      transform: translateX(5px);
    }
    
    .footer-bottom {
      text-align: center;
      padding-top: 3rem;
      margin-top: 3rem;
      border-top: 1px solid var(--gray-800);
      color: var(--gray-500);
      font-size: 0.9rem;
    }
    
    /* MODALS */
    .modal {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: rgba(0, 0, 0, 0.8);
      display: none;
      align-items: center;
      justify-content: center;
      z-index: 3000;
      padding: 1rem;
      animation: fadeIn 0.3s ease;
    }
    
    @keyframes fadeIn {
      from { opacity: 0; }
      to { opacity: 1; }
    }
    
    .modal.open {
      display: flex;
    }
    
    .modal-content {
      background: var(--light);
      border-radius: var(--radius-lg);
      max-width: 500px;
      width: 100%;
      max-height: 90vh;
      overflow-y: auto;
      animation: slideUp 0.4s ease;
    }
    
    @keyframes slideUp {
      from { opacity: 0; transform: translateY(50px); }
      to { opacity: 1; transform: translateY(0); }
    }
    
    .modal-header {
      padding: 1.5rem 2rem;
      border-bottom: 1px solid var(--gray-200);
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    
    .modal-body {
      padding: 2rem;
    }
    
    .form-group {
      margin-bottom: 1.5rem;
    }
    
    .form-label {
      display: block;
      margin-bottom: 0.5rem;
      font-weight: 500;
    }
    
    .form-control {
      width: 100%;
      padding: 0.875rem 1rem;
      border: 1px solid var(--gray-300);
      border-radius: var(--radius-sm);
      font-family: 'Inter', sans-serif;
      font-size: 1rem;
      transition: var(--transition);
    }
    
    .form-control:focus {
      outline: none;
      border-color: var(--primary);
      box-shadow: 0 0 0 3px rgba(0, 0, 0, 0.05);
    }
    
    /* NOTIFICATION */
    .notification {
      position: fixed;
      top: 1.5rem;
      right: 1.5rem;
      padding: 1rem 1.5rem;
      background: var(--success);
      color: var(--light);
      border-radius: var(--radius-sm);
      box-shadow: var(--shadow-lg);
      z-index: 4000;
      display: none;
      align-items: center;
      gap: 0.75rem;
      animation: slideInRight 0.3s ease;
    }
    
    @keyframes slideInRight {
      from { transform: translateX(100%); opacity: 0; }
      to { transform: translateX(0); opacity: 1; }
    }
    
    .notification.show {
      display: flex;
    }
    
    .notification.error {
      background: var(--danger);
    }
    
    .notification.warning {
      background: var(--warning);
    }
    
    /* LOADER */
    .loader {
      display: inline-block;
      width: 20px;
      height: 20px;
      border: 3px solid rgba(255, 255, 255, 0.3);
      border-radius: 50%;
      border-top-color: var(--light);
      animation: spin 1s ease-in-out infinite;
    }
    
    @keyframes spin {
      to { transform: rotate(360deg); }
    }
    
    /* SEARCH MODAL */
    .search-modal {
      background: rgba(0, 0, 0, 0.95);
    }
    
    .search-modal-content {
      max-width: 800px;
      background: transparent;
      box-shadow: none;
    }
    
    .search-modal-header {
      border-bottom: none;
      padding-bottom: 0;
    }
    
    .search-input-large {
      width: 100%;
      padding: 1.5rem 2rem 1.5rem 4rem;
      border: none;
      border-radius: var(--radius-lg);
      font-size: 1.25rem;
      background: var(--light);
      color: var(--dark);
    }
    
    .search-results {
      max-height: 60vh;
      overflow-y: auto;
      margin-top: 2rem;
      background: var(--light);
      border-radius: var(--radius-lg);
      padding: 1rem;
    }
    
    .search-result-item {
      display: flex;
      gap: 1rem;
      padding: 1rem;
      border-bottom: 1px solid var(--gray-200);
      cursor: pointer;
      transition: var(--transition);
    }
    
    .search-result-item:hover {
      background: var(--gray-50);
    }
    
    .search-result-image {
      width: 80px;
      height: 80px;
      object-fit: cover;
      border-radius: var(--radius-sm);
    }
    
    /* PROMOTER MODAL */
    .promoter-modal .modal-content {
      max-width: 600px;
    }
    
    .promoter-card {
      background: linear-gradient(135deg, #f8f9fa 0%, #e9ecef 100%);
      padding: 2rem;
      border-radius: var(--radius-lg);
      margin-bottom: 2rem;
    }
    
    .promo-stats {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 1rem;
      margin: 1.5rem 0;
    }
    
    .stat-box {
      background: white;
      padding: 1.5rem;
      border-radius: var(--radius-md);
      text-align: center;
      box-shadow: var(--shadow-sm);
    }
    
    .stat-value {
      font-size: 2rem;
      font-weight: 800;
      color: var(--primary);
      margin-bottom: 0.5rem;
    }
    
    .stat-label {
      color: var(--gray-600);
      font-size: 0.9rem;
    }
    
    /* RESPONSIVE */
    @media (max-width: 1200px) {
      .header-container {
        flex-wrap: wrap;
      }
      
      .search-container {
        order: 3;
        max-width: 100%;
        margin-top: 1rem;
      }
    }
    
    @media (max-width: 992px) {
      .hero h1 {
        font-size: 2.75rem;
      }
      
      .products-grid {
        grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
      }
      
      .cart-sidebar {
        width: 100%;
      }
      
      .promo-stats {
        grid-template-columns: 1fr;
      }
    }
    
    @media (max-width: 768px) {
      .header-container {
        flex-direction: column;
        gap: 1rem;
      }
      
      .nav-links {
        gap: 1rem;
      }
      
      .search-container {
        order: 0;
        margin-top: 0;
      }
      
      .hero h1 {
        font-size: 2.25rem;
      }
      
      .hero p {
        font-size: 1.1rem;
      }
      
      .section-title {
        font-size: 2rem;
      }
      
      .filters {
        flex-direction: column;
        align-items: flex-start;
      }
    }
    
    @media (max-width: 576px) {
      .container {
        padding: 0 1rem;
      }
      
      .hero-btns {
        flex-direction: column;
        width: 100%;
      }
      
      .hero-btns .btn {
        width: 100%;
      }
      
      .products-grid {
        grid-template-columns: 1fr;
      }
      
      .product-actions {
        flex-direction: column;
      }
      
      .btn-add, .btn-view {
        width: 100%;
      }
      
      .search-input-large {
        padding: 1.25rem 1.5rem 1.25rem 3.5rem;
        font-size: 1.1rem;
      }
    }
  </style>
</head>
<body>
  <!-- HEADER -->
  <header>
    <div class="header-container">
      <a href="#home" class="brand">
        <i class="fas fa-shoe-prints"></i>
        <span>SwagpeaceSneakers</span>
      </a>
      
      <div class="search-container">
        <input type="text" class="search-input" placeholder="Search products..." id="search-input">
        <i class="fas fa-search search-icon"></i>
      </div>
      
      <nav class="nav-links">
        <a href="#home">Home</a>
        <a href="#products">Products</a>
        <a href="#features">Why Us</a>
        <a href="#tracking">Track Order</a>
      </nav>
      
      <div class="nav-icons">
        <button class="nav-icon-btn" onclick="openSearch()">
          <i class="fas fa-search"></i>
        </button>
        <button class="nav-icon-btn" onclick="openLogin()">
          <i class="fas fa-user"></i>
        </button>
        <button class="nav-icon-btn" onclick="toggleCart()">
          <i class="fas fa-shopping-bag"></i>
          <span class="cart-count" id="cart-header-count">0</span>
        </button>
      </div>
    </div>
  </header>
  
  <!-- PROMOTER BANNER (Only shows if coming from promo link) -->
  <div class="promoter-banner" id="promoter-banner" style="display: none;">
    <div class="container">
      <h3><i class="fas fa-gift"></i> Welcome! You have a special discount</h3>
      <p>Use promo code below to get <strong>10% OFF</strong> your first order</p>
      <div class="promo-code">
        <span id="active-promo-code">SWAGPEACE10</span>
        <button onclick="applyPromoCode()">
          <i class="fas fa-copy"></i> Apply Code
        </button>
      </div>
      <p style="font-size: 0.9rem; opacity: 0.8;">This code was shared by one of our promoters</p>
    </div>
  </div>
  
  <!-- HERO -->
  <section class="hero" id="home">
    <div class="hero-content">
      <h1>Premium Streetwear & Sneakers</h1>
      <p>Discover the latest collection of authentic sneakers, iPhones & perfumes. Secure payments via PayFast with fast delivery across South Africa.</p>
      <div class="hero-btns">
        <button class="btn btn-primary" onclick="scrollToProducts()">
          <i class="fas fa-shopping-bag"></i> Shop Now
        </button>
        <button class="btn btn-outline" onclick="toggleCart()">
          <i class="fas fa-shopping-cart"></i> View Cart
        </button>
        <button class="btn btn-secondary" onclick="openPromoterInfo()">
          <i class="fas fa-users"></i> Become a Promoter
        </button>
      </div>
    </div>
  </section>
  
  <!-- PRODUCTS -->
  <main class="container">
    <section id="products">
      <div class="section-header">
        <h2 class="section-title">Featured Collection</h2>
        <p class="section-subtitle">Curated selection of premium sneakers, latest iPhones, and exclusive fragrances</p>
      </div>
      
      <div class="filters">
        <div class="filter-categories">
          <button class="filter-btn active" onclick="filterProducts('all')">All Products</button>
          <button class="filter-btn" onclick="filterProducts('sneakers')">Sneakers</button>
          <button class="filter-btn" onclick="filterProducts('iphones')">iPhones</button>
          <button class="filter-btn" onclick="filterProducts('perfumes')">Perfumes</button>
        </div>
        
        <div class="cart-summary">
          <i class="fas fa-shopping-bag"></i>
          <span><span id="cart-count">0</span> items • R<span id="cart-total">0.00</span></span>
        </div>
      </div>
      
      <div class="products-grid" id="products-container">
        <!-- Products will be dynamically inserted here -->
      </div>
    </section>
    
    <!-- FEATURES -->
    <section id="features">
      <div class="section-header">
        <h2 class="section-title">Why Choose SwagpeaceSneakers</h2>
        <p class="section-subtitle">We deliver premium products with exceptional service</p>
      </div>
      
      <div class="features">
        <div class="feature-card">
          <div class="feature-icon">
            <i class="fas fa-shield-alt"></i>
          </div>
          <h3 class="feature-title">Secure Payments</h3>
          <p class="feature-desc">All transactions encrypted with SSL and processed via PayFast for maximum security.</p>
        </div>
        
        <div class="feature-card">
          <div class="feature-icon">
            <i class="fas fa-shipping-fast"></i>
          </div>
          <h3 class="feature-title">Fast Delivery</h3>
          <p class="feature-desc">Delivery within 3-5 business days across South Africa with order tracking.</p>
        </div>
        
        <div class="feature-card">
          <div class="feature-icon">
            <i class="fas fa-check-circle"></i>
          </div>
          <h3 class="feature-title">Authentic Products</h3>
          <p class="feature-desc">100% authentic sneakers, iPhones and perfumes with manufacturer warranty.</p>
        </div>
        
        <div class="feature-card">
          <div class="feature-icon">
            <i class="fas fa-headset"></i>
          </div>
          <h3 class="feature-title">24/7 Support</h3>
          <p class="feature-desc">Dedicated customer support via WhatsApp, email, and phone for all your queries.</p>
        </div>
      </div>
    </section>
    
    <!-- ORDER TRACKING -->
    <section id="tracking">
      <div class="section-header">
        <h2 class="section-title">Track Your Order</h2>
        <p class="section-subtitle">Enter your order ID to check the status of your delivery</p>
      </div>
      
      <div class="feature-card" style="max-width: 600px; margin: 0 auto;">
        <div class="form-group">
          <label class="form-label">Order ID</label>
          <input type="text" id="track-input" class="form-control" placeholder="e.g. SWAG-123456">
        </div>
        <button class="btn btn-primary" onclick="trackOrder()" style="width: 100%;">
          <i class="fas fa-search"></i> Track Order
        </button>
        <div id="track-result" style="margin-top: 1.5rem;"></div>
      </div>
    </section>
  </main>
  
  <!-- CART SIDEBAR -->
  <aside class="cart-sidebar" id="cart-sidebar">
    <div class="cart-header">
      <h3>Your Shopping Bag</h3>
      <button class="cart-close" onclick="toggleCart()">
        <i class="fas fa-times"></i>
      </button>
    </div>
    
    <div class="cart-items" id="cart-items">
      <!-- Cart items will be dynamically inserted here -->
      <div style="text-align: center; padding: 3rem 1rem; color: var(--gray-500);">
        <i class="fas fa-shopping-bag" style="font-size: 3rem; margin-bottom: 1rem; opacity: 0.3;"></i>
        <p>Your cart is empty</p>
        <button class="btn btn-outline" onclick="scrollToProducts(); toggleCart();" style="margin-top: 1rem;">
          <i class="fas fa-shopping-bag"></i> Start Shopping
        </button>
      </div>
    </div>
    
    <div class="cart-footer" id="cart-footer" style="display: none;">
      <div class="cart-totals">
        <div class="cart-total-row">
          <span>Subtotal</span>
          <span>R<span id="cart-subtotal">0.00</span></span>
        </div>
        
        <!-- Discount Row (Only shows when promo is applied) -->
        <div class="cart-total-row discount-row" id="discount-row" style="display: none;">
          <span>Discount (10%)</span>
          <span>-R<span id="discount-amount">0.00</span></span>
        </div>
        
        <div class="cart-total-row">
          <span>Shipping</span>
          <span>R100.00</span>
        </div>
        <div class="cart-total-row final">
          <span>Total</span>
          <span>R<span id="cart-grandtotal">0.00</span></span>
        </div>
      </div>
      
      <!-- Promo Code Input -->
      <div style="margin-bottom: 1rem;">
        <div class="form-group" style="margin-bottom: 0.5rem;">
          <input type="text" id="promo-code-input" class="form-control" placeholder="Promo code (e.g. SWAGPEACE10)">
        </div>
        <button class="btn btn-outline" onclick="applyPromoCodeFromInput()" style="width: 100%;">
          <i class="fas fa-tag"></i> Apply Promo Code
        </button>
      </div>
      
      <button class="btn btn-primary" onclick="checkout()" style="width: 100%;">
        <i class="fas fa-lock"></i> Proceed to Checkout
      </button>
      
      <button class="btn btn-outline" onclick="clearCart()" style="width: 100%; margin-top: 1rem;">
        <i class="fas fa-trash-alt"></i> Clear Cart
      </button>
    </div>
  </aside>
  
  <!-- SEARCH MODAL -->
  <div class="modal search-modal" id="search-modal">
    <div class="modal-content search-modal-content">
      <div class="modal-header search-modal-header">
        <h3 style="color: white; margin-bottom: 1rem;">Search Products</h3>
        <button class="cart-close" onclick="closeSearch()" style="color: white;">
          <i class="fas fa-times"></i>
        </button>
      </div>
      <div class="modal-body">
        <div style="position: relative;">
          <input type="text" class="search-input-large" placeholder="Type to search for products..." id="search-modal-input">
          <i class="fas fa-search" style="position: absolute; left: 1.5rem; top: 50%; transform: translateY(-50%); color: var(--gray-500);"></i>
        </div>
        <div class="search-results" id="search-results">
          <!-- Search results will appear here -->
          <div style="text-align: center; padding: 2rem; color: var(--gray-500);">
            <i class="fas fa-search" style="font-size: 2rem; margin-bottom: 1rem; opacity: 0.3;"></i>
            <p>Start typing to search for products</p>
          </div>
        </div>
      </div>
    </div>
  </div>
  
  <!-- LOGIN MODAL -->
  <div class="modal" id="login-modal">
    <div class="modal-content">
      <div class="modal-header">
        <h3><i class="fas fa-user"></i> Account Login</h3>
        <button class="cart-close" onclick="closeLogin()">
          <i class="fas fa-times"></i>
        </button>
      </div>
      <div class="modal-body">
        <div class="form-group">
          <label class="form-label">Email Address</label>
          <input type="email" id="login-email" class="form-control" placeholder="you@example.com">
        </div>
        <div class="form-group">
          <label class="form-label">Password</label>
          <input type="password" id="login-password" class="form-control" placeholder="••••••••">
        </div>
        <button class="btn btn-primary" onclick="login()" style="width: 100%;">
          <i class="fas fa-sign-in-alt"></i> Sign In
        </button>
        <p style="text-align: center; margin-top: 1.5rem; color: var(--gray-500); font-size: 0.9rem;">
          New customer? <a href="#" style="color: var(--primary);" onclick="closeLogin(); scrollToProducts();">Continue as guest</a>
        </p>
      </div>
    </div>
  </div>
  
  <!-- CHECKOUT MODAL -->
  <div class="modal" id="checkout-modal">
    <div class="modal-content">
      <div class="modal-header">
        <h3><i class="fas fa-lock"></i> Complete Your Order</h3>
        <button class="cart-close" onclick="closeCheckout()">
          <i class="fas fa-times"></i>
        </button>
      </div>
      <div class="modal-body">
        <div id="checkout-form">
          <!-- Checkout form will be dynamically inserted here -->
        </div>
      </div>
    </div>
  </div>
  
  <!-- PROMOTER INFO MODAL -->
  <div class="modal promoter-modal" id="promoter-modal">
    <div class="modal-content">
      <div class="modal-header">
        <h3><i class="fas fa-users"></i> Become a Promoter</h3>
        <button class="cart-close" onclick="closePromoterInfo()">
          <i class="fas fa-times"></i>
        </button>
      </div>
      <div class="modal-body">
        <div class="promoter-card">
          <h4 style="margin-bottom: 1rem;">Earn Commission by Promoting SwagpeaceSneakers</h4>
          <p>Share your unique referral link and earn <strong>10% commission</strong> on every sale made through your link!</p>
          
          <div class="promo-stats">
            <div class="stat-box">
              <div class="stat-value">10%</div>
              <div class="stat-label">Commission Rate</div>
            </div>
            <div class="stat-box">
              <div class="stat-value" id="promoter-earnings">R0</div>
              <div class="stat-label">Your Earnings</div>
            </div>
            <div class="stat-box">
              <div class="stat-value" id="promoter-sales">0</div>
              <div class="stat-label">Sales Made</div>
            </div>
            <div class="stat-box">
              <div class="stat-value" id="promoter-clicks">0</div>
              <div class="stat-label">Link Clicks</div>
            </div>
          </div>
          
          <div class="form-group">
            <label class="form-label">Your Promo Code</label>
            <div style="display: flex; gap: 0.5rem;">
              <input type="text" class="form-control" value="SWAGPEACE10" id="promoter-code" readonly>
              <button class="btn btn-secondary" onclick="copyPromoterCode()">
                <i class="fas fa-copy"></i> Copy
              </button>
            </div>
          </div>
          
          <div class="form-group">
            <label class="form-label">Your Referral Link</label>
            <div style="display: flex; gap: 0.5rem;">
              <input type="text" class="form-control" value="https://swagpeace.co.za/?promo=SWAGPEACE10" id="referral-link" readonly>
              <button class="btn btn-secondary" onclick="copyReferralLink()">
                <i class="fas fa-copy"></i> Copy
              </button>
            </div>
          </div>
          
          <p style="color: var(--gray-600); font-size: 0.9rem; margin-top: 1rem;">
            <i class="fas fa-info-circle"></i> New customers using your link will get 10% off their first order
          </p>
        </div>
        
        <button class="btn btn-primary" onclick="closePromoterInfo()" style="width: 100%;">
          <i class="fas fa-check"></i> Got It!
        </button>
      </div>
    </div>
  </div>
  
  <!-- FOOTER -->
  <footer>
    <div class="footer-content">
      <div class="footer-section">
        <h3>SwagpeaceSneakers</h3>
        <p>Premium streetwear, sneakers, iPhones and perfumes. Secure payments, fast delivery across South Africa.</p>
        <div style="margin-top: 1.5rem;">
          <button class="btn btn-secondary" onclick="scrollToProducts()">
            <i class="fas fa-shopping-bag"></i> Shop Now
          </button>
        </div>
      </div>
      
      <div class="footer-section">
        <h3>Quick Links</h3>
        <ul class="footer-links">
          <li><a href="#home"><i class="fas fa-chevron-right"></i> Home</a></li>
          <li><a href="#products"><i class="fas fa-chevron-right"></i> Products</a></li>
          <li><a href="#tracking"><i class="fas fa-chevron-right"></i> Track Order</a></li>
          <li><a href="#" onclick="toggleCart()"><i class="fas fa-chevron-right"></i> View Cart</a></li>
        </ul>
      </div>
      
      <div class="footer-section">
        <h3>Contact Us</h3>
        <ul class="footer-links">
          <li><a href="tel:+27871234567"><i class="fas fa-phone"></i> 087 123 4567</a></li>
          <li><a href="mailto:support@swagpeace.co.za"><i class="fas fa-envelope"></i> support@swagpeace.co.za</a></li>
          <li><a href="https://wa.me/27871234567"><i class="fab fa-whatsapp"></i> WhatsApp Orders</a></li>
          <li><a href="#"><i class="fas fa-map-marker-alt"></i> Johannesburg, SA</a></li>
        </ul>
      </div>
      
      <div class="footer-section">
        <h3>Secure Shopping</h3>
        <p style="color: var(--gray-400); margin-bottom: 1rem;">100% secure payments via PayFast with SSL encryption.</p>
        <div style="display: flex; gap: 1rem; margin-top: 1rem;">
          <i class="fas fa-lock" style="color: var(--success);"></i>
          <i class="fab fa-cc-visa" style="color: var(--gray-400); font-size: 1.5rem;"></i>
          <i class="fab fa-cc-mastercard" style="color: var(--gray-400); font-size: 1.5rem;"></i>
          <i class="fab fa-cc-paypal" style="color: var(--gray-400); font-size: 1.5rem;"></i>
        </div>
      </div>
    </div>
    
    <div class="footer-bottom">
      <p>© 2025 SwagpeaceSneakers. All rights reserved. • Premium Streetwear & Sneakers</p>
      <p style="margin-top: 0.5rem;">PayFast Certified Merchant • Secure SSL Encryption</p>
    </div>
  </footer>
  
  <!-- NOTIFICATION -->
  <div class="notification" id="notification">
    <i class="fas fa-check-circle"></i>
    <span id="notification-text">Product added to cart</span>
  </div>

  <script>
    // UPDATED PRODUCT DATA WITH ALL REQUESTED CHANGES
    const products = [
      // Sneakers - UPDATED AS REQUESTED
      {
        id: 'SC001',
        category: 'sneakers',
        title: 'Nike Flyknit',
        image: 'https://images.unsplash.com/photo-1549298916-b41d501d3772?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1412&q=80',
        description: 'Nike Flyknit with lightweight, flexible construction and superior comfort.',
        price: 1500,
        originalPrice: 1700,
        featured: true
      },
      {
        id: 'SC002',
        category: 'sneakers',
        title: 'Nike Air Force 1',
        image: 'https://images.unsplash.com/photo-1600269452121-4f2416e55c28?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1470&q=80',
        description: 'Classic Nike Air Force 1 with iconic design and premium leather.',
        price: 2000,
        originalPrice: 2200,
        featured: true
      },
      {
        id: 'SC003',
        category: 'sneakers',
        title: 'Nike Air Max Pro',
        image: 'https://images.unsplash.com/photo-1515955656352-a1fa3ffcd111?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1470&q=80',
        description: 'Nike Air Max Pro with advanced cushioning and visible air unit.',
        price: 1800,
        originalPrice: 2000,
        featured: false
      },
      {
        id: 'SC004',
        category: 'sneakers',
        title: 'Nike Air Max 90',
        image: 'https://images.unsplash.com/photo-1514989940723-e8e51635b782?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1470&q=80',
        description: 'Iconic Nike Air Max 90 with retro design and modern comfort.',
        price: 1600,
        originalPrice: 1800,
        featured: true
      },
      {
        id: 'SC005',
        category: 'sneakers',
        title: 'Nike Air Zoom',
        image: 'https://images.unsplash.com/photo-1606107557195-0e29a4b5b4aa?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1464&q=80',
        description: 'Nike Air Zoom with responsive zoom air cushioning for maximum comfort.',
        price: 1200,
        originalPrice: 1400,
        featured: false
      },
      
      // iPhones - REMOVED iPhone 13 Mini and iPhone 13 Pro as requested
      {
        id: 'IP11',
        category: 'iphones',
        title: 'iPhone 11 (64GB)',
        image: 'https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1480&q=80',
        description: 'iPhone 11 in black, 64GB storage, dual camera system.',
        price: 5500,
        originalPrice: 6000,
        featured: true
      },
      {
        id: 'IP12',
        category: 'iphones',
        title: 'iPhone 12 (64GB)',
        image: 'https://images.unsplash.com/photo-1611791484670-ce19b801d192?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1470&q=80',
        description: 'iPhone 12 with A14 Bionic chip and ceramic shield.',
        price: 6500,
        originalPrice: 7000,
        featured: true
      },
      {
        id: 'IP12P',
        category: 'iphones',
        title: 'iPhone 12 Pro (128GB)',
        image: 'https://images.unsplash.com/photo-1605236453806-6ff36851218e?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1470&q=80',
        description: 'iPhone 12 Pro with Pro camera system and lidar scanner.',
        price: 7500,
        originalPrice: 8000,
        featured: false
      },
      {
        id: 'IP11PM',
        category: 'iphones',
        title: 'iPhone 11 Pro Max (256GB)',
        image: 'https://images.unsplash.com/photo-1573148195900-7845dcb9b127?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1469&q=80',
        description: 'iPhone 11 Pro Max in midnight green, triple camera system.',
        price: 7000,
        originalPrice: 7500,
        featured: true
      },
      {
        id: 'IP12M',
        category: 'iphones',
        title: 'iPhone 12 Mini (64GB)',
        image: 'https://images.unsplash.com/photo-1611472173362-3f53dbd65d80?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1470&q=80',
        description: 'Compact iPhone 12 Mini with full features in small form factor.',
        price: 7000,
        originalPrice: 7500,
        featured: false
      },
      
      // Perfumes - REMOVED Zara for Men and Dior Sauvage as requested
      {
        id: 'PF01',
        category: 'perfumes',
        title: 'Tobacco Vanille 100ml',
        image: 'https://images.unsplash.com/photo-1541643600914-78b084683601?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1469&q=80',
        description: 'Tobacco Vanille premium fragrance with rich, warm notes.',
        price: 550,
        originalPrice: 650,
        featured: true
      },
      {
        id: 'PF02',
        category: 'perfumes',
        title: 'Chanel No. 5 100ml',
        image: 'https://images.unsplash.com/photo-1541643600914-78b084683601?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1469&q=80',
        description: 'Iconic Chanel No. 5 perfume - timeless and elegant.',
        price: 1800,
        originalPrice: 2000,
        featured: true
      }
    ];
    
    // Cart management
    let cart = JSON.parse(localStorage.getItem('swagpeace_cart')) || [];
    let currentFilter = 'all';
    let activePromoCode = null;
    let discountApplied = false;
    let discountAmount = 0;
    
    // Promoter system
    const promoterSystem = {
      activePromo: 'SWAGPEACE10',
      discountRate: 0.10, // 10% discount
      commissionRate: 0.10, // 10% commission for promoter
      promoHistory: JSON.parse(localStorage.getItem('promoter_history')) || [],
      
      // Check URL for promo code
      checkUrlForPromo: function() {
        const urlParams = new URLSearchParams(window.location.search);
        const promo = urlParams.get('promo');
        
        if (promo && (promo === 'SWAGPEACE10' || promo === 'SWAG10' || promo.startsWith('SWAG'))) {
          // Show promoter banner
          document.getElementById('promoter-banner').style.display = 'block';
          document.getElementById('active-promo-code').textContent = promo;
          
          // Auto-apply the promo code if customer is new
          if (!localStorage.getItem('has_used_promo')) {
            this.applyPromo(promo);
          }
          
          // Track the promoter click
          this.trackPromoterClick(promo);
        }
      },
      
      // Apply promo code
      applyPromo: function(code) {
        if (code === 'SWAGPEACE10' || code === 'SWAG10' || code.startsWith('SWAG')) {
          activePromoCode = code;
          discountApplied = true;
          localStorage.setItem('active_promo', code);
          localStorage.setItem('has_used_promo', 'true');
          showNotification(`Promo code applied! You get 10% OFF`, 'success');
          updateCartUI();
          return true;
        }
        return false;
      },
      
      // Track promoter click
      trackPromoterClick: function(promoCode) {
        // Get promoter stats
        let stats = JSON.parse(localStorage.getItem('promoter_stats')) || {};
        if (!stats[promoCode]) {
          stats[promoCode] = { clicks: 0, sales: 0, earnings: 0 };
        }
        
        stats[promoCode].clicks++;
        localStorage.setItem('promoter_stats', JSON.stringify(stats));
        
        // Update promoter modal if open
        updatePromoterStats();
      },
      
      // Track promoter sale
      trackPromoterSale: function(orderTotal, promoCode) {
        if (!promoCode) return;
        
        // Get promoter stats
        let stats = JSON.parse(localStorage.getItem('promoter_stats')) || {};
        if (!stats[promoCode]) {
          stats[promoCode] = { clicks: 0, sales: 0, earnings: 0 };
        }
        
        const commission = orderTotal * this.commissionRate;
        stats[promoCode].sales++;
        stats[promoCode].earnings += commission;
        localStorage.setItem('promoter_stats', JSON.stringify(stats));
        
        // Update promoter modal if open
        updatePromoterStats();
      }
    };
    
    // Initialize the page
    document.addEventListener('DOMContentLoaded', () => {
      renderProducts();
      updateCartUI();
      
      // Setup search functionality
      setupSearch();
      
      // Check for promo code in URL
      promoterSystem.checkUrlForPromo();
      
      // Check if there's a saved promo
      const savedPromo = localStorage.getItem('active_promo');
      if (savedPromo) {
        promoterSystem.applyPromo(savedPromo);
      }
      
      // Check URL for tracking parameter
      const urlParams = new URLSearchParams(window.location.search);
      const orderId = urlParams.get('track');
      if (orderId) {
        document.getElementById('track-input').value = orderId;
        trackOrder();
        document.getElementById('tracking').scrollIntoView({ behavior: 'smooth' });
      }
    });
    
    // Update promoter stats display
    function updatePromoterStats() {
      const stats = JSON.parse(localStorage.getItem('promoter_stats')) || {};
      const promoCode = 'SWAGPEACE10'; // Default promo code
      
      if (stats[promoCode]) {
        document.getElementById('promoter-earnings').textContent = 'R' + stats[promoCode].earnings.toFixed(2);
        document.getElementById('promoter-sales').textContent = stats[promoCode].sales;
        document.getElementById('promoter-clicks').textContent = stats[promoCode].clicks;
      }
    }
    
    // Setup search functionality
    function setupSearch() {
      const searchInput = document.getElementById('search-input');
      const searchModalInput = document.getElementById('search-modal-input');
      
      // Header search input
      searchInput.addEventListener('input', function() {
        performSearch(this.value);
      });
      
      // Search modal input
      searchModalInput.addEventListener('input', function() {
        performSearch(this.value, true);
      });
      
      // Search on Enter key
      searchInput.addEventListener('keypress', function(e) {
        if (e.key === 'Enter') {
          performSearch(this.value);
        }
      });
      
      searchModalInput.addEventListener('keypress', function(e) {
        if (e.key === 'Enter') {
          performSearch(this.value, true);
        }
      });
    }
    
    // Perform search
    function performSearch(query, isModal = false) {
      if (!query.trim()) {
        if (isModal) {
          document.getElementById('search-results').innerHTML = `
            <div style="text-align: center; padding: 2rem; color: var(--gray-500);">
              <i class="fas fa-search" style="font-size: 2rem; margin-bottom: 1rem; opacity: 0.3;"></i>
              <p>Start typing to search for products</p>
            </div>
          `;
        }
        return;
      }
      
      const searchTerm = query.toLowerCase();
      const results = products.filter(product => 
        product.title.toLowerCase().includes(searchTerm) ||
        product.description.toLowerCase().includes(searchTerm) ||
        product.category.toLowerCase().includes(searchTerm)
      );
      
      if (isModal) {
        displaySearchResults(results, query);
      } else {
        // If searching from header, update the main products grid
        displaySearchResultsInGrid(results);
      }
    }
    
    // Display search results in modal
    function displaySearchResults(results, query) {
      const resultsContainer = document.getElementById('search-results');
      
      if (results.length === 0) {
        resultsContainer.innerHTML = `
          <div style="text-align: center; padding: 2rem; color: var(--gray-500);">
            <i class="fas fa-search" style="font-size: 2rem; margin-bottom: 1rem; opacity: 0.3;"></i>
            <h4>No results found</h4>
            <p>No products found for "${query}"</p>
          </div>
        `;
        return;
      }
      
      resultsContainer.innerHTML = `
        <div style="margin-bottom: 1rem; color: var(--gray-600);">
          Found ${results.length} product${results.length !== 1 ? 's' : ''} for "${query}"
        </div>
      `;
      
      results.forEach(product => {
        const resultItem = document.createElement('div');
        resultItem.className = 'search-result-item';
        resultItem.onclick = () => {
          viewProduct(product.id);
          closeSearch();
        };
        
        const discount = product.originalPrice 
          ? Math.round(((product.originalPrice - product.price) / product.originalPrice) * 100)
          : 0;
        
        resultItem.innerHTML = `
          <img src="${product.image}" alt="${product.title}" class="search-result-image">
          <div style="flex: 1;">
            <div style="display: flex; justify-content: space-between; align-items: flex-start;">
              <h4 style="margin-bottom: 0.5rem;">${product.title}</h4>
              <span style="color: var(--primary); font-weight: 700;">R${product.price}</span>
            </div>
            <div style="display: flex; gap: 0.5rem; margin-bottom: 0.5rem;">
              <span style="background: var(--gray-100); color: var(--gray-700); padding: 0.25rem 0.5rem; border-radius: 4px; font-size: 0.8rem;">
                ${product.category}
              </span>
              ${discount > 0 ? `<span style="background: var(--secondary); color: white; padding: 0.25rem 0.5rem; border-radius: 4px; font-size: 0.8rem;">SAVE ${discount}%</span>` : ''}
            </div>
            <p style="color: var(--gray-600); font-size: 0.9rem;">${product.description.substring(0, 80)}...</p>
          </div>
        `;
        
        resultsContainer.appendChild(resultItem);
      });
    }
    
    // Display search results in main grid
    function displaySearchResultsInGrid(results) {
      const container = document.getElementById('products-container');
      
      if (results.length === 0) {
        container.innerHTML = `
          <div style="grid-column: 1 / -1; text-align: center; padding: 4rem 1rem;">
            <i class="fas fa-search" style="font-size: 3rem; color: var(--gray-300); margin-bottom: 1rem;"></i>
            <h3>No products found</h3>
            <p style="color: var(--gray-500);">Try a different search term</p>
          </div>
        `;
        return;
      }
      
      container.innerHTML = '';
      
      results.forEach(product => {
        const productCard = document.createElement('div');
        productCard.className = 'product-card';
        
        const discount = product.originalPrice 
          ? Math.round(((product.originalPrice - product.price) / product.originalPrice) * 100)
          : 0;
        
        productCard.innerHTML = `
          ${discount > 0 ? `<div class="product-badge">SAVE ${discount}%</div>` : ''}
          ${product.featured ? `<div class="product-badge" style="left: auto; right: 1rem; background: var(--accent);">FEATURED</div>` : ''}
          
          <img src="${product.image}" alt="${product.title}" class="product-image" loading="lazy">
          
          <div class="product-info">
            <div class="product-category">${product.category.toUpperCase()}</div>
            <h3 class="product-title">${product.title}</h3>
            <p class="product-description">${product.description}</p>
            
            <div class="product-price">
              <span class="price-current">R${product.price}</span>
              ${product.originalPrice ? `<span class="price-original">R${product.originalPrice}</span>` : ''}
            </div>
            
            <div class="product-actions">
              <button class="btn-add" onclick="addToCart('${product.id}')">
                <i class="fas fa-cart-plus"></i> Add to Cart
              </button>
              <button class="btn-view" onclick="viewProduct('${product.id}')">
                <i class="fas fa-eye"></i>
              </button>
            </div>
          </div>
        `;
        
        container.appendChild(productCard);
      });
    }
    
    // Open search modal
    function openSearch() {
      const searchModal = document.getElementById('search-modal');
      searchModal.classList.add('open');
      document.body.style.overflow = 'hidden';
      
      // Focus on search input
      setTimeout(() => {
        const searchInput = document.getElementById('search-modal-input');
        searchInput.focus();
      }, 100);
    }
    
    // Close search modal
    function closeSearch() {
      const searchModal = document.getElementById('search-modal');
      searchModal.classList.remove('open');
      document.body.style.overflow = '';
      
      // Clear search results
      document.getElementById('search-results').innerHTML = `
        <div style="text-align: center; padding: 2rem; color: var(--gray-500);">
          <i class="fas fa-search" style="font-size: 2rem; margin-bottom: 1rem; opacity: 0.3;"></i>
          <p>Start typing to search for products</p>
        </div>
      `;
      
      // Clear input
      document.getElementById('search-modal-input').value = '';
      
      // Re-render products if we were showing search results
      renderProducts();
    }
    
    // Apply promo code from input
    function applyPromoCodeFromInput() {
      const promoInput = document.getElementById('promo-code-input');
      const code = promoInput.value.trim().toUpperCase();
      
      if (!code) {
        showNotification('Please enter a promo code', 'error');
        return;
      }
      
      if (promoterSystem.applyPromo(code)) {
        promoInput.value = '';
      } else {
        showNotification('Invalid promo code', 'error');
      }
    }
    
    // Apply promo code (from banner)
    function applyPromoCode() {
      const code = document.getElementById('active-promo-code').textContent;
      promoterSystem.applyPromo(code);
    }
    
    // Render products based on filter
    function renderProducts() {
      const container = document.getElementById('products-container');
      container.innerHTML = '';
      
      const filteredProducts = currentFilter === 'all' 
        ? products 
        : products.filter(p => p.category === currentFilter);
      
      if (filteredProducts.length === 0) {
        container.innerHTML = `
          <div style="grid-column: 1 / -1; text-align: center; padding: 4rem 1rem;">
            <i class="fas fa-search" style="font-size: 3rem; color: var(--gray-300); margin-bottom: 1rem;"></i>
            <h3>No products found</h3>
            <p style="color: var(--gray-500);">Try a different category</p>
          </div>
        `;
        return;
      }
      
      filteredProducts.forEach(product => {
        const productCard = document.createElement('div');
        productCard.className = 'product-card';
        
        const discount = product.originalPrice 
          ? Math.round(((product.originalPrice - product.price) / product.originalPrice) * 100)
          : 0;
        
        productCard.innerHTML = `
          ${discount > 0 ? `<div class="product-badge">SAVE ${discount}%</div>` : ''}
          ${product.featured ? `<div class="product-badge" style="left: auto; right: 1rem; background: var(--accent);">FEATURED</div>` : ''}
          
          <img src="${product.image}" alt="${product.title}" class="product-image" loading="lazy">
          
          <div class="product-info">
            <div class="product-category">${product.category.toUpperCase()}</div>
            <h3 class="product-title">${product.title}</h3>
            <p class="product-description">${product.description}</p>
            
            <div class="product-price">
              <span class="price-current">R${product.price}</span>
              ${product.originalPrice ? `<span class="price-original">R${product.originalPrice}</span>` : ''}
            </div>
            
            <div class="product-actions">
              <button class="btn-add" onclick="addToCart('${product.id}')">
                <i class="fas fa-cart-plus"></i> Add to Cart
              </button>
              <button class="btn-view" onclick="viewProduct('${product.id}')">
                <i class="fas fa-eye"></i>
              </button>
            </div>
          </div>
        `;
        
        container.appendChild(productCard);
      });
    }
    
    // Filter products by category
    function filterProducts(category) {
      currentFilter = category;
      
      // Update active filter button
      document.querySelectorAll('.filter-btn').forEach(btn => {
        btn.classList.remove('active');
      });
      
      const activeBtn = Array.from(document.querySelectorAll('.filter-btn')).find(btn => 
        btn.textContent.toLowerCase().includes(category) || 
        (category === 'all' && btn.textContent.includes('All'))
      );
      
      if (activeBtn) {
        activeBtn.classList.add('active');
      }
      
      renderProducts();
      document.getElementById('products').scrollIntoView({ behavior: 'smooth' });
    }
    
    // Add product to cart
    function addToCart(productId) {
      const product = products.find(p => p.id === productId);
      if (!product) return;
      
      const existingItem = cart.find(item => item.id === productId);
      
      if (existingItem) {
        existingItem.quantity += 1;
      } else {
        cart.push({
          id: product.id,
          title: product.title,
          price: product.price,
          image: product.image,
          category: product.category,
          quantity: 1
        });
      }
      
      saveCart();
      updateCartUI();
      showNotification(`${product.title} added to cart`);
      
      // Briefly highlight the cart button
      const cartBtn = document.querySelector('.nav-icon-btn:nth-child(3)');
      cartBtn.style.transform = 'scale(1.1)';
      setTimeout(() => {
        cartBtn.style.transform = 'scale(1)';
      }, 300);
    }
    
    // Update cart UI - FIXED: Removed multiplication display
    function updateCartUI() {
      const itemCount = cart.reduce((total, item) => total + item.quantity, 0);
      const subtotal = cart.reduce((total, item) => total + (item.price * item.quantity), 0);
      
      // Calculate discount if applied
      discountAmount = 0;
      if (discountApplied) {
        discountAmount = subtotal * promoterSystem.discountRate;
      }
      
      const discountedSubtotal = subtotal - discountAmount;
      const shipping = 100;
      const total = discountedSubtotal + shipping;
      
      // Update cart counts
      document.getElementById('cart-count').textContent = itemCount;
      document.getElementById('cart-header-count').textContent = itemCount;
      document.getElementById('cart-total').textContent = total.toFixed(2);
      
      // Update cart sidebar
      const cartItems = document.getElementById('cart-items');
      const cartFooter = document.getElementById('cart-footer');
      
      if (itemCount === 0) {
        cartItems.innerHTML = `
          <div style="text-align: center; padding: 3rem 1rem; color: var(--gray-500);">
            <i class="fas fa-shopping-bag" style="font-size: 3rem; margin-bottom: 1rem; opacity: 0.3;"></i>
            <p>Your cart is empty</p>
            <button class="btn btn-outline" onclick="scrollToProducts(); toggleCart();" style="margin-top: 1rem;">
              <i class="fas fa-shopping-bag"></i> Start Shopping
            </button>
          </div>
        `;
        cartFooter.style.display = 'none';
      } else {
        cartItems.innerHTML = '';
        cart.forEach(item => {
          const cartItem = document.createElement('div');
          cartItem.className = 'cart-item';
          
          // Calculate total for this item
          const itemTotal = (item.price * item.quantity).toFixed(2);
          
          cartItem.innerHTML = `
            <img src="${item.image}" alt="${item.title}" class="cart-item-image" loading="lazy">
            <div class="cart-item-details">
              <div class="cart-item-title">${item.title}</div>
              <div class="cart-item-price">R${itemTotal}</div>
              <div class="cart-item-actions">
                <button class="quantity-btn" onclick="updateCartQuantity('${item.id}', -1)">
                  <i class="fas fa-minus"></i>
                </button>
                <span class="quantity-display">${item.quantity}</span>
                <button class="quantity-btn" onclick="updateCartQuantity('${item.id}', 1)">
                  <i class="fas fa-plus"></i>
                </button>
                <button class="cart-item-remove" onclick="removeFromCart('${item.id}')">
                  <i class="fas fa-trash"></i>
                </button>
              </div>
            </div>
          `;
          cartItems.appendChild(cartItem);
        });
        
        // Update totals with discount
        document.getElementById('cart-subtotal').textContent = subtotal.toFixed(2);
        document.getElementById('discount-amount').textContent = discountAmount.toFixed(2);
        document.getElementById('cart-grandtotal').textContent = total.toFixed(2);
        
        // Show/hide discount row
        const discountRow = document.getElementById('discount-row');
        if (discountApplied && discountAmount > 0) {
          discountRow.style.display = 'flex';
        } else {
          discountRow.style.display = 'none';
        }
        
        cartFooter.style.display = 'block';
      }
    }
    
    // Update cart item quantity
    function updateCartQuantity(productId, change) {
      const item = cart.find(item => item.id === productId);
      if (!item) return;
      
      item.quantity += change;
      
      if (item.quantity <= 0) {
        cart = cart.filter(item => item.id !== productId);
        showNotification('Item removed from cart', 'warning');
      }
      
      saveCart();
      updateCartUI();
    }
    
    // Remove item from cart
    function removeFromCart(productId) {
      cart = cart.filter(item => item.id !== productId);
      saveCart();
      updateCartUI();
      showNotification('Item removed from cart', 'warning');
    }
    
    // Clear cart
    function clearCart() {
      if (cart.length === 0) return;
      
      if (confirm('Are you sure you want to clear your cart?')) {
        cart = [];
        saveCart();
        updateCartUI();
        showNotification('Cart cleared', 'warning');
      }
    }
    
    // Save cart to localStorage
    function saveCart() {
      localStorage.setItem('swagpeace_cart', JSON.stringify(cart));
    }
    
    // Toggle cart sidebar
    function toggleCart() {
      const sidebar = document.getElementById('cart-sidebar');
      sidebar.classList.toggle('open');
      
      // Prevent body scrolling when cart is open
      document.body.style.overflow = sidebar.classList.contains('open') ? 'hidden' : '';
    }
    
    // View product details
    function viewProduct(productId) {
      const product = products.find(p => p.id === productId);
      if (!product) return;
      
      const modal = document.createElement('div');
      modal.className = 'modal open';
      modal.innerHTML = `
        <div class="modal-content">
          <div class="modal-header">
            <h3>${product.title}</h3>
            <button class="cart-close" onclick="this.closest('.modal').remove(); document.body.style.overflow = '';">
              <i class="fas fa-times"></i>
            </button>
          </div>
          <div class="modal-body">
            <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 2rem;">
              <div>
                <img src="${product.image}" alt="${product.title}" style="width: 100%; border-radius: var(--radius-md);" loading="lazy">
              </div>
              <div>
                <div style="margin-bottom: 1rem;">
                  <span style="background: var(--gray-100); color: var(--gray-700); padding: 0.25rem 0.75rem; border-radius: 50px; font-size: 0.85rem; font-weight: 500;">
                    ${product.category.toUpperCase()}
                  </span>
                  ${product.featured ? `<span style="background: var(--accent); color: white; padding: 0.25rem 0.75rem; border-radius: 50px; font-size: 0.85rem; font-weight: 500; margin-left: 0.5rem;">FEATURED</span>` : ''}
                </div>
                
                <h4 style="margin-bottom: 1rem;">${product.title}</h4>
                <p style="color: var(--gray-600); margin-bottom: 1.5rem;">${product.description}</p>
                
                <div style="margin-bottom: 2rem;">
                  <div style="font-size: 2rem; font-weight: 800; color: var(--primary);">R${product.price}</div>
                  ${product.originalPrice ? `<div style="color: var(--gray-500); text-decoration: line-through;">R${product.originalPrice}</div>` : ''}
                </div>
                
                <button class="btn btn-primary" onclick="addToCart('${product.id}'); this.closest('.modal').remove(); document.body.style.overflow = '';" style="width: 100%;">
                  <i class="fas fa-cart-plus"></i> Add to Cart
                </button>
                
                <button class="btn btn-outline" onclick="this.closest('.modal').remove(); document.body.style.overflow = '';" style="width: 100%; margin-top: 1rem;">
                  Continue Shopping
                </button>
              </div>
            </div>
          </div>
        </div>
      `;
      
      document.body.appendChild(modal);
      document.body.style.overflow = 'hidden';
      
      // Close modal when clicking outside
      modal.addEventListener('click', (e) => {
        if (e.target === modal) {
          modal.remove();
          document.body.style.overflow = '';
        }
      });
    }
    
    // Checkout process
    function checkout() {
      if (cart.length === 0) {
        showNotification('Your cart is empty', 'error');
        return;
      }
      
      const subtotal = cart.reduce((total, item) => total + (item.price * item.quantity), 0);
      
      // Calculate discount
      let discount = 0;
      if (discountApplied) {
        discount = subtotal * promoterSystem.discountRate;
      }
      
      const discountedSubtotal = subtotal - discount;
      const shipping = 100;
      const total = discountedSubtotal + shipping;
      
      const checkoutModal = document.getElementById('checkout-modal');
      const checkoutForm = document.getElementById('checkout-form');
      
      checkoutForm.innerHTML = `
        <div class="form-group">
          <label class="form-label">Full Name *</label>
          <input type="text" id="checkout-name" class="form-control" placeholder="John Doe" required>
        </div>
        
        <div class="form-group">
          <label class="form-label">Email Address *</label>
          <input type="email" id="checkout-email" class="form-control" placeholder="john@example.com" required>
        </div>
        
        <div class="form-group">
          <label class="form-label">Phone Number *</label>
          <input type="tel" id="checkout-phone" class="form-control" placeholder="082 123 4567" required>
        </div>
        
        <div class="form-group">
          <label class="form-label">Delivery Address *</label>
          <textarea id="checkout-address" class="form-control" placeholder="123 Street Name, City, Postal Code" rows="3" required></textarea>
        </div>
        
        <div style="background: var(--gray-50); padding: 1.5rem; border-radius: var(--radius-md); margin: 1.5rem 0;">
          <h4 style="margin-bottom: 1rem;">Order Summary</h4>
          ${cart.map(item => `
            <div style="display: flex; justify-content: space-between; margin-bottom: 0.5rem;">
              <span>${item.title} × ${item.quantity}</span>
              <span>R${(item.price * item.quantity).toFixed(2)}</span>
            </div>
          `).join('')}
          
          <hr style="margin: 1rem 0; border: none; border-top: 1px solid var(--gray-300);">
          
          <div style="display: flex; justify-content: space-between; margin-bottom: 0.5rem;">
            <span>Subtotal</span>
            <span>R${subtotal.toFixed(2)}</span>
          </div>
          
          ${discount > 0 ? `
            <div style="display: flex; justify-content: space-between; margin-bottom: 0.5rem; color: var(--success);">
              <span>Discount (10%)</span>
              <span>-R${discount.toFixed(2)}</span>
            </div>
          ` : ''}
          
          <div style="display: flex; justify-content: space-between; margin-bottom: 0.5rem;">
            <span>Shipping</span>
            <span>R${shipping.toFixed(2)}</span>
          </div>
          
          <div style="display: flex; justify-content: space-between; font-weight: 700; font-size: 1.25rem; margin-top: 1rem;">
            <span>Total</span>
            <span>R${total.toFixed(2)}</span>
          </div>
        </div>
        
        <button class="btn btn-primary" onclick="processOrder()" style="width: 100%;">
          <i class="fas fa-lock"></i> Complete Order & Pay
        </button>
        
        <p style="text-align: center; color: var(--gray-500); font-size: 0.9rem; margin-top: 1rem;">
          You'll be redirected to PayFast for secure payment
        </p>
      `;
      
      checkoutModal.classList.add('open');
      document.body.style.overflow = 'hidden';
    }
    
    // Process order
    function processOrder() {
      const name = document.getElementById('checkout-name').value;
      const email = document.getElementById('checkout-email').value;
      const phone = document.getElementById('checkout-phone').value;
      const address = document.getElementById('checkout-address').value;
      
      // Validate form
      if (!name || !email || !phone || !address) {
        showNotification('Please fill in all required fields', 'error');
        return;
      }
      
      // Validate email format
      const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
      if (!emailRegex.test(email)) {
        showNotification('Please enter a valid email address', 'error');
        return;
      }
      
      // Create order
      const orderId = 'SWAG-' + Date.now() + '-' + Math.random().toString(36).substring(2, 6).toUpperCase();
      const subtotal = cart.reduce((total, item) => total + (item.price * item.quantity), 0);
      const discount = discountApplied ? subtotal * promoterSystem.discountRate : 0;
      const discountedSubtotal = subtotal - discount;
      const shipping = 100;
      const total = discountedSubtotal + shipping;
      
      const order = {
        id: orderId,
        date: new Date().toISOString(),
        customer: { name, email, phone, address },
        items: [...cart],
        subtotal,
        discount: discountApplied ? discount : 0,
        discountCode: discountApplied ? activePromoCode : null,
        shipping,
        total,
        status: 'Processing',
        payment: 'Pending'
      };
      
      // Save order
      saveOrder(order);
      
      // Track promoter sale if promo was used
      if (discountApplied && activePromoCode) {
        promoterSystem.trackPromoterSale(total, activePromoCode);
      }
      
      // Show success message
      closeCheckout();
      toggleCart();
      
      setTimeout(() => {
        showNotification(`Order #${orderId} created successfully! Check your email for confirmation.`);
        
        // Show order confirmation
        const confirmationModal = document.createElement('div');
        confirmationModal.className = 'modal open';
        confirmationModal.innerHTML = `
          <div class="modal-content">
            <div class="modal-header">
              <h3><i class="fas fa-check-circle" style="color: var(--success);"></i> Order Confirmed!</h3>
              <button class="cart-close" onclick="this.closest('.modal').remove(); document.body.style.overflow = '';">
                <i class="fas fa-times"></i>
              </button>
            </div>
            <div class="modal-body">
              <div style="text-align: center; padding: 1rem 0 2rem;">
                <i class="fas fa-check-circle" style="font-size: 4rem; color: var(--success); margin-bottom: 1.5rem;"></i>
                <h3 style="margin-bottom: 1rem;">Thank you for your order!</h3>
                <p style="color: var(--gray-600); margin-bottom: 2rem;">
                  Order #${orderId} has been confirmed. We've sent a confirmation email to <strong>${email}</strong>.
                </p>
                
                <div style="background: var(--gray-50); padding: 1.5rem; border-radius: var(--radius-md); margin-bottom: 2rem;">
                  <div style="display: flex; justify-content: space-between; margin-bottom: 0.75rem;">
                    <span>Order Total:</span>
                    <span style="font-weight: 700; font-size: 1.25rem;">R${total.toFixed(2)}</span>
                  </div>
                  <div style="display: flex; justify-content: space-between; margin-bottom: 0.75rem;">
                    <span>Status:</span>
                    <span style="color: var(--accent); font-weight: 600;">Processing</span>
                  </div>
                  <div style="display: flex; justify-content: space-between;">
                    <span>Delivery:</span>
                    <span>3-5 business days</span>
                  </div>
                </div>
                
                <button class="btn btn-primary" onclick="this.closest('.modal').remove(); document.body.style.overflow = ''; scrollToProducts();">
                  <i class="fas fa-shopping-bag"></i> Continue Shopping
                </button>
                
                <button class="btn btn-outline" onclick="this.closest('.modal').remove(); document.body.style.overflow = ''; document.getElementById('track-input').value = '${orderId}'; trackOrder(); document.getElementById('tracking').scrollIntoView();" style="margin-top: 1rem;">
                  <i class="fas fa-truck"></i> Track Order
                </button>
              </div>
            </div>
          </div>
        `;
        
        document.body.appendChild(confirmationModal);
        document.body.style.overflow = 'hidden';
      }, 500);
      
      // Clear cart and promo
      cart = [];
      discountApplied = false;
      activePromoCode = null;
      discountAmount = 0;
      saveCart();
      localStorage.removeItem('active_promo');
      updateCartUI();
    }
    
    // Save order to localStorage
    function saveOrder(order) {
      const orders = JSON.parse(localStorage.getItem('swagpeace_orders')) || [];
      orders.push(order);
      localStorage.setItem('swagpeace_orders', JSON.stringify(orders));
      
      // Simulate sending email
      console.log('Order confirmation email sent to:', order.customer.email);
    }
    
    // Track order
    function trackOrder() {
      const orderId = document.getElementById('track-input').value.trim().toUpperCase();
      const resultDiv = document.getElementById('track-result');
      
      if (!orderId) {
        resultDiv.innerHTML = `
          <div style="background: var(--gray-50); padding: 1.5rem; border-radius: var(--radius-md); text-align: center; color: var(--gray-600);">
            <i class="fas fa-info-circle" style="margin-bottom: 1rem; font-size: 2rem;"></i>
            <p>Please enter an order ID</p>
          </div>
        `;
        return;
      }
      
      const orders = JSON.parse(localStorage.getItem('swagpeace_orders')) || [];
      const order = orders.find(o => o.id === orderId);
      
      if (!order) {
        resultDiv.innerHTML = `
          <div style="background: #fff5f5; padding: 1.5rem; border-radius: var(--radius-md); text-align: center; color: var(--danger);">
            <i class="fas fa-exclamation-circle" style="margin-bottom: 1rem; font-size: 2rem;"></i>
            <h4 style="margin-bottom: 0.5rem;">Order Not Found</h4>
            <p>We couldn't find an order with ID: ${orderId}</p>
            <p style="font-size: 0.9rem; margin-top: 1rem;">Please check your order confirmation email for the correct ID.</p>
          </div>
        `;
        return;
      }
      
      const statusColors = {
        'Processing': 'var(--accent)',
        'Shipped': 'var(--warning)',
        'Delivered': 'var(--success)',
        'Cancelled': 'var(--danger)'
      };
      
      resultDiv.innerHTML = `
        <div style="background: var(--gray-50); padding: 1.5rem; border-radius: var(--radius-md);">
          <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 1.5rem;">
            <div>
              <h4 style="margin-bottom: 0.25rem;">Order #${order.id}</h4>
              <p style="color: var(--gray-600); font-size: 0.9rem;">Placed on ${new Date(order.date).toLocaleDateString()}</p>
            </div>
            <span style="background: ${statusColors[order.status] || 'var(--gray-500)'}; color: white; padding: 0.5rem 1rem; border-radius: 50px; font-weight: 600;">
              ${order.status}
            </span>
          </div>
          
          <div style="margin-bottom: 1.5rem;">
            <h5 style="margin-bottom: 0.75rem;">Order Details</h5>
            <div style="display: flex; justify-content: space-between; margin-bottom: 0.5rem;">
              <span>Subtotal</span>
              <span>R${order.subtotal.toFixed(2)}</span>
            </div>
            
            ${order.discount > 0 ? `
              <div style="display: flex; justify-content: space-between; margin-bottom: 0.5rem; color: var(--success);">
                <span>Discount (10%)</span>
                <span>-R${order.discount.toFixed(2)}</span>
              </div>
            ` : ''}
            
            <div style="display: flex; justify-content: space-between; margin-bottom: 0.5rem;">
              <span>Shipping</span>
              <span>R${order.shipping.toFixed(2)}</span>
            </div>
            <div style="display: flex; justify-content: space-between; font-weight: 700; border-top: 1px solid var(--gray-300); padding-top: 0.75rem; margin-top: 0.75rem;">
              <span>Total</span>
              <span>R${order.total.toFixed(2)}</span>
            </div>
          </div>
          
          <div>
            <h5 style="margin-bottom: 0.75rem;">Delivery Address</h5>
            <p style="color: var(--gray-700);">${order.customer.address}</p>
          </div>
          
          <div style="margin-top: 1.5rem; text-align: center;">
            <p style="color: var(--gray-600); font-size: 0.9rem;">
              Need help? <a href="mailto:support@swagpeace.co.za" style="color: var(--primary);">Contact our support team</a>
            </p>
          </div>
        </div>
      `;
    }
    
    // Login functionality
    function openLogin() {
      document.getElementById('login-modal').classList.add('open');
      document.body.style.overflow = 'hidden';
    }
    
    function closeLogin() {
      document.getElementById('login-modal').classList.remove('open');
      document.body.style.overflow = '';
    }
    
    function login() {
      const email = document.getElementById('login-email').value;
      const password = document.getElementById('login-password').value;
      
      // Simple validation
      if (!email || !password) {
        showNotification('Please enter email and password', 'error');
        return;
      }
      
      // In a real app, you would make an API call here
      showNotification('Welcome back to SwagpeaceSneakers!');
      closeLogin();
    }
    
    // Promoter info modal
    function openPromoterInfo() {
      updatePromoterStats();
      document.getElementById('promoter-modal').classList.add('open');
      document.body.style.overflow = 'hidden';
    }
    
    function closePromoterInfo() {
      document.getElementById('promoter-modal').classList.remove('open');
      document.body.style.overflow = '';
    }
    
    function copyPromoterCode() {
      const code = document.getElementById('promoter-code').value;
      navigator.clipboard.writeText(code);
      showNotification('Promo code copied to clipboard!');
    }
    
    function copyReferralLink() {
      const link = document.getElementById('referral-link').value;
      navigator.clipboard.writeText(link);
      showNotification('Referral link copied to clipboard!');
    }
    
    // Close checkout modal
    function closeCheckout() {
      document.getElementById('checkout-modal').classList.remove('open');
      document.body.style.overflow = '';
    }
    
    // Show notification
    function showNotification(message, type = 'success') {
      const notification = document.getElementById('notification');
      const notificationText = document.getElementById('notification-text');
      
      notificationText.textContent = message;
      notification.className = `notification ${type} show`;
      
      // Update icon based on type
      const icon = notification.querySelector('i');
      if (type === 'error') {
        icon.className = 'fas fa-exclamation-circle';
      } else if (type === 'warning') {
        icon.className = 'fas fa-exclamation-triangle';
      } else {
        icon.className = 'fas fa-check-circle';
      }
      
      // Hide after 3 seconds
      setTimeout(() => {
        notification.classList.remove('show');
      }, 3000);
    }
    
    // Utility functions
    function scrollToProducts() {
      document.getElementById('products').scrollIntoView({ behavior: 'smooth' });
    }
    
    // Close modals when clicking outside
    document.addEventListener('click', (e) => {
      // Close cart when clicking outside (on overlay)
      if (e.target.classList.contains('modal')) {
        e.target.classList.remove('open');
        document.body.style.overflow = '';
      }
    });
    
    // Add smooth scrolling for anchor links
    document.querySelectorAll('a[href^="#"]').forEach(anchor => {
      anchor.addEventListener('click', function(e) {
        if (this.getAttribute('href') === '#') return;
        
        e.preventDefault();
        const targetId = this.getAttribute('href');
        const targetElement = document.querySelector(targetId);
        
        if (targetElement) {
          targetElement.scrollIntoView({
            behavior: 'smooth'
          });
        }
      });
    });
  </script>
</body>
</html>
