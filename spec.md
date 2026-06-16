# Transaction List Feature Specification

## Overview

**Transaction List** provides users with a comprehensive, paginated view of their historical bank transactions. Users can browse their transaction history, search by date range and amount, and filter by creditor name for easy account reconciliation and audit trail verification.

## Functional Requirements

### 2.1 Transaction Data Display

Each transaction shall display the following fields:

| Field | Format | Example |
|-------|--------|---------|
| **Date** | DD.MM.YYYY | 15.06.2026 |
| **Creditor Name** | Text (max 70 chars) | Raiffeisen Bank AG |
| **IBAN** | IBAN format with country | DE89370400440532013000 |
| **Amount** | Decimal with 2 places | 250.50 |
| **Currency** | ISO 4217 code | EUR, USD |
| **Status** | Icon/Badge | ✓ Completed |

### 2.2 Pagination

- **Page Size**: Exactly 20 transactions per page
- **Navigation**: 
  - Previous/Next buttons
  - Page number display (e.g., "Page 3 of 15")
  - Jump to page input field
  - First/Last page shortcuts
- **Total Count**: Display total transaction count at top
- **Current Position**: Show transaction range (e.g., "Showing 41-60 of 150")

### 2.3 Search and Filter Capabilities

#### 2.3.1 Date Range Filter
- **Start Date** picker (from date)
- **End Date** picker (to date)
- Default: Show last 30 days
- Validation: End date must be ≥ start date
- Format: DD.MM.YYYY

#### 2.3.2 Amount Range Filter
- **Minimum Amount** input (optional)
- **Maximum Amount** input (optional)
- Validation: Max amount ≥ min amount, positive values only
- Currency: EUR (or default account currency)
- Precision: 2 decimal places

#### 2.3.3 Creditor Name Search
- Free-text input field
- Search type: **Partial match** (case-insensitive)
- Matches against creditor name only
- Placeholder: "Search by name..."
- Real-time or on-demand filtering (on button click or Enter key)

### 2.4 Filter Behavior

- **Multiple Filters**: All filters combine with AND logic
  - E.g., date range AND amount range AND name = only transactions matching ALL criteria
- **Filter Persistence**: Remember last applied filters during session
- **Clear Filters**: Single "Reset" button to clear all filters
- **Filter Indicator**: Show active filter count badge

### 2.5 Sorting

- **Default Sort**: Date, descending (newest first)
- **Sort Options**: User can click column headers to sort by:
  - Date (asc/desc)
  - Amount (asc/desc)
  - Creditor Name (A-Z, Z-A)
- **Sort Indicator**: Visually indicate sort column and direction (arrow icon)

### 2.6 Empty States

- **No Transactions**: "No transactions found" message with icon
- **No Results After Filter**: "No transactions match your filters. Try adjusting date range or amount range."
- **Empty Account**: "Your transaction history is empty."

## UI/UX Considerations

### 3.1 Layout
- **List Format**: Responsive table or card-based layout
- **Desktop**: 2-column layout (filters on left sidebar, transactions on right)
- **Mobile**: Full-width, filters in collapsible drawer or sticky header
- **Sticky Header**: Column headers remain visible on scroll

### 3.2 Filter UI Placement
- Desktop: Left sidebar (200-280px width)
- Mobile: Collapsible header with "Filters" button
- Position filters above transaction list on mobile

### 3.3 Mobile Responsiveness
- **Breakpoints**:
  - Mobile: ≤640px
  - Tablet: 641-1024px
  - Desktop: ≥1025px
- **Critical Fields on Mobile**: Date, Amount, Creditor Name (IBAN optional, expandable)
- **Touch-friendly**: Minimum 44px tap targets for buttons/inputs

### 3.4 Loading States
- Display skeleton loader while fetching transactions
- Show loading spinner during filter application
- Disable pagination buttons while loading

### 3.5 Error States
- **Load Failure**: "Failed to load transactions. Please try again." with retry button
- **Filter Error**: Display validation messages inline (e.g., "End date must be after start date")
- **Network Timeout**: Timeout after 10 seconds with retry option

### 3.6 Visual Design (Raiffeisen Bank Style)
- **Primary Colors**: 
  - Yellow (#FFD700 or Raiffeisen brand yellow)
  - Black (#1A1A1A) for text
  - White backgrounds
- **Accent Colors**:
  - Green (#2ECC71) for success/completed
  - Red (#E74C3C) for errors or outgoing transfers
  - Gray (#95A5A6) for pending
- **Typography**: 
  - Sans-serif font (e.g., Roboto, Inter)
  - High contrast for accessibility
  - Clear labeling with help text where needed
- **Trust Elements**:
  - Professional, clean layout
  - Clear security indicators (IBAN format validation)
  - Consistent spacing and alignment

## Business Rules

### 4.1 Transaction Visibility
- Users can only view their own transactions
- Delegated users (power of attorney) may see account holder's transactions based on role
- Transactions are immutable (read-only)

### 4.2 Data Retention
- Display transactions for the past 5 years
- Older transactions available via archive export
- Retention policy complies with regulatory requirements

### 4.3 Permissions
- **View**: Required permission `account:read`
- **Export**: Optional, requires permission `account:export`
- **Filter**: No additional permissions required

### 4.4 Audit Logging
- Log all transaction searches with:
  - User ID
  - Timestamp
  - Filters applied
  - Number of results
- Retain audit logs for 3 years

## Technical Considerations

### 5.1 API Endpoints

**GET /api/v1/accounts/{accountId}/transactions**
```json
Query Parameters:
- page: integer (default: 1)
- pageSize: integer (default: 20, max: 100)
- dateFrom: ISO 8601 date (YYYY-MM-DD)
- dateTo: ISO 8601 date (YYYY-MM-DD)
- amountMin: decimal
- amountMax: decimal
- creditorName: string (search term)
- sortBy: date|amount|name (default: date)
- sortOrder: asc|desc (default: desc)

Response:
{
  "data": [
    {
      "id": "txn_12345",
      "date": "2026-06-15",
      "creditorName": "Raiffeisen Bank AG",
      "iban": "DE89370400440532013000",
      "amount": 250.50,
      "currency": "EUR",
      "status": "completed",
      "reference": "INV-2026-0042"
    }
  ],
  "pagination": {
    "page": 1,
    "pageSize": 20,
    "totalItems": 150,
    "totalPages": 8
  }
}
```

### 5.2 Performance
- Paginate to avoid loading all records
- Cache transaction list for 5 minutes (user can force refresh)
- Index database queries on date, amount, creditorName
- API response time target: ≤ 500ms

### 5.3 Caching Strategy
- Client-side: Cache current page results for 5 minutes
- Server-side: Transaction data cached per account
- Cache invalidation: New transaction received → clear cache

### 5.4 Filter Persistence
- Store last applied filters in browser localStorage
- Restore filters on page reload
- Clear on logout

## Acceptance Criteria

- [ ] User can view list of transactions with all required fields (date, creditor, IBAN, amount, currency)
- [ ] Pagination displays exactly 20 transactions per page
- [ ] Pagination navigation works: forward, backward, jump to page
- [ ] Date range filter correctly filters transactions
- [ ] Amount range filter correctly filters transactions
- [ ] Creditor name search (partial match, case-insensitive) works
- [ ] Multiple filters combine with AND logic
- [ ] Filter "Reset" button clears all filters
- [ ] Default sort is by date, descending (newest first)
- [ ] User can sort by date, amount, and creditor name
- [ ] Sort indicator shows active column and direction
- [ ] Empty state message displays when no transactions exist
- [ ] No results message displays when filters match nothing
- [ ] Loading state displays while fetching data
- [ ] Error message displays and retry works on failed load
- [ ] Mobile layout is responsive and usable on phones
- [ ] Filter UI is accessible on mobile (collapsible or drawer)
- [ ] Filters persist during session
- [ ] API returns data within 500ms
- [ ] No JavaScript errors in console
- [ ] Accessibility: WCAG 2.1 AA compliance (keyboard navigation, screen reader support, color contrast)