# Pantry Management System

A professional office dashboard for managing pantry inventory, tracking usage, and analyzing expenses.

## Features

### 📊 Dashboard Overview
- Total items in stock counter
- Low stock alerts with reorder notifications
- Monthly expense tracking
- Interactive usage statistics with graphs

### 📦 Inventory Management
- Add, edit, and delete pantry items
- Track item details: name, category, quantity, supplier, price
- Automatic low-stock alerts when quantity < threshold
- Search and filter by item name or category
- Real-time stock status indicators

### 📈 Usage Tracking
- Record daily/weekly consumption by department
- Generate usage reports over time
- Interactive bar charts for weekly and department usage
- Historical usage records table

### 📋 Analytics & Reports
- Monthly spending breakdown by category
- Pie chart for category-wise expenses
- Line chart for cost trends over time
- Top items by value analysis
- Stock level progress bars
- Export reports as Excel/PDF

## Technology Stack

- **Frontend**: React 18 with modern hooks
- **Styling**: TailwindCSS for professional UI
- **Charts**: Recharts for interactive data visualization
- **Icons**: Lucide React for clean iconography
- **Export**: jsPDF and XLSX for report generation

## Installation

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm start
```

3. Open [http://localhost:3000](http://localhost:3000) in your browser

## Usage

### Adding Items
1. Navigate to Inventory tab
2. Click "Add Item" button
3. Fill in item details (name, category, quantity, threshold, price, supplier)
4. Submit to add to inventory

### Recording Usage
1. Go to Usage tab
2. Click "Record Usage" button
3. Select date, item, quantity used, and department
4. Submit to track consumption

### Viewing Analytics
1. Access Analytics tab for comprehensive reports
2. View category expenses, monthly trends, and stock levels
3. Export data as Excel or PDF reports

## Key Components

- **Dashboard**: Overview with key metrics and charts
- **Inventory**: CRUD operations for pantry items
- **Usage**: Consumption tracking and reporting
- **Analytics**: Advanced charts and export functionality

## Professional Features

- Clean, office-appropriate design
- Responsive layout for all devices
- Real-time data updates
- Professional color palette
- Intuitive navigation
- Comprehensive reporting

Perfect for office environments to efficiently manage pantry resources and track expenses!