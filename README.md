# Smart Resource System - Expense Tracker

A modern, interactive expense tracker web app with a fantasy-inspired UI design. Built with React, Tailwind CSS, and Recharts for beautiful analytics.

## ✨ Features

### User Input System
- Add expenses with amount, category, date, and notes
- Quick-add buttons for common expenses
- Edit and delete existing entries

### Smart Categorization
- Auto-detect categories based on keywords
- 6 color-coded categories: Food, Travel, Education, Entertainment, Bills, Others
- Manual category selection available

### Dashboard Analytics
- Monthly and weekly spending summaries
- Interactive pie chart for category distribution
- Line chart showing spending over time
- Bar chart for category comparison

### Insights & Suggestions
- Financial health score calculation
- Overspending trend detection
- Cost-saving suggestions
- Weekly spending feedback
- Budget tracking with progress bar

### User Experience
- Smooth animations and transitions
- Hover effects and micro-interactions
- Fully responsive design (mobile + desktop)
- Glassmorphism and neumorphism styling
- Floating particle background animations
- LocalStorage data persistence

## 🎨 Design Theme

- **Fantasy-inspired UI** with soft, dreamy aesthetics
- **Primary colors**: Soft Pink + White
- **Complementary colors**: Lavender, Peach, Soft Purple
- **Glassmorphism/Neumorphism cards** with blur effects
- **Smooth gradients** from pink to pastel tones
- **Harmonized chart colors** for visual consistency

## 🚀 Setup Instructions

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn package manager

### Installation

1. Navigate to the project directory:
```bash
cd SmartResourseSyste
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open your browser and navigate to the URL shown in the terminal (usually `http://localhost:5173`)

### Build for Production

```bash
npm run build
```

The built files will be in the `dist` directory.

## 📁 Project Structure

```
SmartResourseSyste/
├── src/
│   ├── components/
│   │   ├── Dashboard.jsx          # Main dashboard layout
│   │   ├── ExpenseForm.jsx        # Add expense form with quick-add
│   │   ├── ExpenseList.jsx        # List of expenses with edit/delete
│   │   ├── AnalyticsPanel.jsx     # Charts and analytics
│   │   └── InsightsPanel.jsx      # Financial insights and suggestions
│   ├── context/
│   │   └── ExpenseContext.jsx     # State management with Context API
│   ├── App.jsx                    # Root component
│   ├── main.jsx                   # React entry point
│   └── index.css                  # Global styles and Tailwind
├── index.html
├── package.json
├── tailwind.config.js
├── postcss.config.js
└── vite.config.js
```

## 🛠️ Technologies Used

- **Frontend**: React 18 with Vite
- **Styling**: Tailwind CSS with custom fantasy theme
- **Charts**: Recharts for interactive visualizations
- **Icons**: Lucide React
- **Date Handling**: date-fns
- **State Management**: React Context API
- **Data Persistence**: LocalStorage

## 📊 Usage

1. **Add Expenses**: Use the form to manually add expenses or click "Quick Add Expenses" for common items
2. **View Analytics**: Check the pie, line, and bar charts to understand your spending patterns
3. **Get Insights**: Review the financial health score and personalized suggestions
4. **Set Budget**: Adjust your monthly budget in the Insights panel
5. **Manage Expenses**: Edit or delete expenses from the Recent Expenses list

## 🎯 Key Highlights

- **Auto-categorization**: The app automatically suggests categories based on expense notes
- **Financial Health Score**: A calculated score (0-100) based on your spending habits
- **Smart Insights**: AI-like suggestions to help you save money
- **Beautiful UI**: Fantasy-themed design with glassmorphism effects
- **Responsive**: Works perfectly on mobile, tablet, and desktop
- **Data Persistence**: All data saved locally in your browser

## 📝 Notes

- The app uses LocalStorage, so your data persists between sessions
- Clear your browser data to reset the app
- The default monthly budget is set to $1000
- All animations are smooth and performant

## 🌟 Future Enhancements

- Export data to CSV/Excel
- Dark mode toggle
- Multi-currency support
- Expense categories customization
- Recurring expenses
- Budget alerts and notifications
- Data backup and sync

---

Built with ✨ magic and modern technology ✨
