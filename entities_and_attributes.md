# Logical Design: Entities and Attributes (Oracle Syntax)

This schema is the comprehensive data model for the Travel Agency database.

---

### AFFILIATION
- **AffiliationCode_PK**: `INT`
- **AffiliationName**: `VARCHAR2(255)`
- **Description**: `CLOB`
- **ContactInfo**: `VARCHAR2(255)`

### AGENT
- **AgentID_PK**: `INT`
- **FirstName**: `VARCHAR2(255)`
- **LastName**: `VARCHAR2(255)`
- **HireDate**: `DATE`
- **Email**: `VARCHAR2(255)`
- **Phone**: `VARCHAR2(50)`
- **CommissionSpecialist**: `CHAR(1)`

### BOOKING
- **BookingID_PK**: `INT`
- **CustomerID_FK**: `INT`
- **PackageID_FK**: `INT`
- **BookingDate**: `DATE`
- **TotalAmount**: `NUMBER(10, 2)`
- **BookingStatus**: `VARCHAR2(50)`
- **PaymentStatus**: `VARCHAR2(50)`
- **Notes**: `CLOB`

### COMMISSION
- **CommissionID_PK**: `INT`
- **ItineraryID_FK**: `INT`
- **ExpectedAmount**: `NUMBER(10, 2)`
- **ActualAmount**: `NUMBER(10, 2)`
- **CommissionDate**: `DATE`
- **DueDate**: `DATE`
- **CommissionStatus**: `VARCHAR2(50)`
- **Note**: `CLOB`

### COMMISSION_PAYMENT
- **PaymentID_PK**: `INT`
- **CommissionID_FK**: `INT`
- **PaymentDate**: `DATE`
- **AmountReceived**: `NUMBER(10, 2)`
- **PaymentMethod**: `VARCHAR2(50)`
- **ReferenceNumber**: `VARCHAR2(255)`
- **Status**: `VARCHAR2(50)`

### CREDIT_CARD
- **CreditCardID_PK**: `INT`
- **CustomerID_FK**: `INT`
- **EncryptedCardNumber**: `VARCHAR2(255)`
- **CardholderName**: `VARCHAR2(255)`
- **ExpiryDate**: `DATE`
- **CardType**: `VARCHAR2(50)`

### CUSTOMER
- **CustomerID_PK**: `INT`
- **FirstName**: `VARCHAR2(255)`
- **LastName**: `VARCHAR2(255)`
- **Address**: `VARCHAR2(255)`
- **Phone**: `VARCHAR2(50)`
- **Email**: `VARCHAR2(255)`
- **CustomerType**: `VARCHAR2(50)`

### CUSTOMER_REWARD
- **CustomerID_PK_FK**: `INT`
- **ProgramID_PK_FK**: `INT`
- **MembershipNumber**: `VARCHAR2(255)`
- **DateJoined**: `DATE`
- **MemberStatus**: `VARCHAR2(50)`

### INVOICE
- **InvoiceID_PK**: `INT`
- **ItineraryID_FK**: `INT`
- **InvoiceDate**: `DATE`
- **DueDate**: `DATE`
- **TotalAmount**: `NUMBER(10, 2)`
- **AmountPaid**: `NUMBER(10, 2)`
- **PaymentDate**: `DATE`
- **InvoiceStatus**: `VARCHAR2(50)`

### ITINERARY
- **ItineraryID_PK**: `INT`
- **BookingID_FK**: `INT`
- **ItineraryName**: `VARCHAR2(255)`
- **StartDate**: `DATE`
- **EndDate**: `DATE`

### ITINERARY_ITEM
- **ItineraryItemID_PK**: `INT`
- **ItineraryID_FK**: `INT`
- **ProductID_FK**: `INT`
- **StartDate**: `DATE`
- **EndDate**: `DATE`
- **Description**: `CLOB`
- **TicketNumber**: `VARCHAR2(255)`
- **Price**: `NUMBER(10, 2)`
- **CommissionAmount**: `NUMBER(10, 2)`
- **Quantity**: `INT`

### PACKAGE
- **PackageID_PK**: `INT`
- **PackageName**: `VARCHAR2(255)`
- **Description**: `CLOB`
- **Duration**: `VARCHAR2(50)`
- **BasePrice**: `NUMBER(10, 2)`
- **IsActive**: `CHAR(1)`
- **TripTypeID_FK**: `INT`

### PACKAGE_PRODUCTS
- **PackageID_PK_FK**: `INT`
- **ProductID_PK_FK**: `INT`
- **SequenceNo**: `INT`

### PRODUCT
- **ProductID_PK**: `INT`
- **ProductName**: `VARCHAR2(255)`
- **ProductCategory_FK**: `INT`
- **SupplierID_FK**: `INT`
- **RepresentativeSupplierID_FK**: `INT`
- **RegionID_FK**: `INT`

### PRODUCT_CATEGORY
- **CategoryID_PK**: `INT`
- **CategoryName**: `VARCHAR2(255)`

### REGION
- **RegionID_PK**: `INT`
- **RegionName**: `VARCHAR2(255)`

### REWARD_PROGRAM
- **ProgramID_PK**: `INT`
- **ProgramName**: `VARCHAR2(255)`
- **AirlinePartner**: `VARCHAR2(255)`
- **Description**: `CLOB`
- **WebsiteLink**: `VARCHAR2(255)`

### SUPPLIER
- **SupplierID_PK**: `INT`
- **SupplierName**: `VARCHAR2(255)`
- **Contact**: `VARCHAR2(255)`
- **Address**: `VARCHAR2(255)`
- **Phone**: `VARCHAR2(50)`

### SUPPLIER_AFFILIATION
- **SupplierID_PK_FK**: `INT`
- **AffiliationCode_PK_FK**: `INT`
- **DateJoined**: `DATE`
- **AffiliationStatus**: `VARCHAR2(50)`

### TRIP_TYPE
- **TripTypeID_PK**: `INT`
- **TripTypeName**: `VARCHAR2(255)`

### USER
- **UserID_PK**: `INT`
- **AgentID_FK**: `INT`
- **CustomerID_FK**: `INT`
- **Username**: `VARCHAR2(255)`
- **PasswordHash**: `VARCHAR2(255)`
- **Role**: `VARCHAR2(50)`
- **IsActive**: `CHAR(1)`