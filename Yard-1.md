# Unified Yard Operations Platform – Technical Architecture
**Allotrac.io – 2025 Product Vision**

## Document Overview

This technical architecture document defines the complete system design for the Unified Yard Operations Platform, consisting of four interconnected applications:

1. **Weighbridge App** - Weight capture and compliance management
2. **Yard/Loader App** - Material handling and loading operations
3. **Kiosk App** - Self-service customer interface
4. **POS (Point of Sale)** - Walk-in transactions and payments

All four applications are built on a **unified domain model** with shared state management, real-time synchronization, and event-driven communication patterns.

---

## Architecture Principles

### 1. Single Source of Truth
- All yard operations are modeled as **YardVisit** sessions
- Central state managed via GraphQL API with Redis pub/sub
- Multi-device consistency through real-time subscriptions

### 2. Event-Driven Architecture
- Each significant action publishes domain events
- Apps subscribe to relevant event streams
- Enables loose coupling and independent deployment

### 3. Offline-First Design
- Apps cache essential data locally
- Queue operations when offline
- Automatic reconciliation on reconnection

### 4. Site-Based Multi-Tenancy
- Each site operates independently
- Site-specific devices, queues, and configurations
- Cross-site reporting for operations managers

### 5. Extensibility
- Apps can operate independently or together
- Modular feature activation per site
- Plugin architecture for payment providers, LPR, scales

---

## Core Domain Model

### Unified Entity: `YardVisit`

The **YardVisit** is the central abstraction representing a single truck's journey through the yard. It serves as the unified state container across all four apps.

```typescript
interface IYardVisit extends DocumentWithMetadata {
  _id: ObjectId
  site: ObjectId
  
  // Visit Identity
  visitNumber: string // Auto-generated unique identifier
  visitType: EYardVisitType // INBOUND_ONLY | OUTBOUND_ONLY | COMBINED
  visitStatus: EYardVisitStatus // CHECKED_IN | IN_PROGRESS | COMPLETED | REJECTED
  
  // Vehicle & Driver Information
  vehicle: {
    registration: string
    emptyWeight?: number // Stored tare weight (kg)
    vehicleType?: string
    vehicleClass?: ObjectId
    isInternal: boolean // Allotrac fleet vs external
    lprConfidence?: number // License plate recognition confidence score
  }
  
  driver?: {
    name?: string
    phone?: string
    userId?: ObjectId // If internal driver
    licenseNumber?: string
  }
  
  // Contact & Billing
  contact?: ObjectId | IContact // Customer/company
  paymentType: EPaymentType // COD | ACCOUNT | PREPAID
  
  // Timeline of Events
  events: IYardVisitEvent[] // Chronological log of all activities
  
  // Inbound Material (tip-off)
  inboundMaterial?: {
    materialType: ObjectId | IItem // What's being tipped
    grossWeight?: number // Weight on arrival (kg)
    tareWeight?: number // Weight after unload (kg)
    netWeight?: number // Calculated or actual
    inspectionStatus?: EInspectionStatus // PENDING | PASSED | CONTAMINATED | REJECTED
    inspectionNotes?: string
    rejectionReason?: string
    photos?: string[] // S3 URLs
    unloadLocation?: string // Bay/pit identifier
  }
  
  // Outbound Material (pickup)
  outboundMaterial?: {
    items: IYardVisitItem[] // Products being loaded
    totalGrossWeight?: number // Loaded weight (kg)
    tareWeight?: number // Empty weight (kg)
    netWeight?: number // Actual product weight
    overweightBlocked?: boolean // Safety flag
    legalWeightLimit?: number
    stagingArea?: string // Where product was staged
    handlingInstructions?: string
  }
  
  // Weights & Measurements
  weights: {
    firstWeigh?: IWeighEvent
    secondWeigh?: IWeighEvent
    finalWeight?: number
    unit: 'kg' | 'tonne'
  }
  
  // Linked Allotrac Job (for internal fleet)
  linkedJob?: ObjectId | IJob
  
  // Orders (can be pre-created or ad-hoc)
  orders: ObjectId[] // Array of YardOrder IDs
  
  // Financial
  charges: IYardCharge[] // All chargeable events
  totalAmount: number
  payments: IYardPayment[]
  invoiceId?: string // SpaceInvoices ID
  
  // Compliance & Safety
  impediments: IYardImpediment[] // Blocks progress
  complianceChecks: IComplianceCheck[]
  
  // Device Tracking
  checkedInBy?: ObjectId // User/device at weighbridge
  handledBy?: ObjectId[] // Loader operators involved
  completedBy?: ObjectId
  
  // Timestamps
  arrivedAt: Date
  departedAt?: Date
  estimatedDuration?: number // minutes
  actualDuration?: number
}

enum EYardVisitType {
  INBOUND_ONLY = 'INBOUND_ONLY',         // Tip-off only
  OUTBOUND_ONLY = 'OUTBOUND_ONLY',       // Pickup only
  COMBINED = 'COMBINED'                   // Both in one visit
}

enum EYardVisitStatus {
  CHECKED_IN = 'CHECKED_IN',             // Arrived, weighed in
  AWAITING_INSPECTION = 'AWAITING_INSPECTION',
  INSPECTION_FAILED = 'INSPECTION_FAILED',
  AWAITING_UNLOAD = 'AWAITING_UNLOAD',
  UNLOADING = 'UNLOADING',
  AWAITING_LOAD = 'AWAITING_LOAD',
  MAKE_UP_IN_PROGRESS = 'MAKE_UP_IN_PROGRESS',
  STAGED = 'STAGED',
  LOADING = 'LOADING',
  AWAITING_WEIGH_OUT = 'AWAITING_WEIGH_OUT',
  WEIGHED_OUT = 'WEIGHED_OUT',
  AWAITING_PAYMENT = 'AWAITING_PAYMENT',
  COMPLETED = 'COMPLETED',
  REJECTED = 'REJECTED',
  CANCELED = 'CANCELED'
}

enum EInspectionStatus {
  PENDING = 'PENDING',
  PASSED = 'PASSED',
  CONTAMINATED = 'CONTAMINATED',
  REJECTED = 'REJECTED'
}
```

### YardVisit Event Timeline

```typescript
interface IYardVisitEvent {
  _id: ObjectId
  eventType: EYardEventType
  timestamp: Date
  triggeredBy: {
    userId?: ObjectId
    deviceId?: string
    deviceType: EYardDeviceType // WEIGHBRIDGE | LOADER_TABLET | KIOSK | POS
    automated: boolean // Was it auto-triggered (e.g., geofence)?
  }
  data: Record<string, any> // Event-specific payload
  photos?: string[]
  notes?: string
}

enum EYardEventType {
  // Entry Events
  VEHICLE_ARRIVED = 'VEHICLE_ARRIVED',
  LPR_DETECTED = 'LPR_DETECTED',
  MANUAL_CHECKIN = 'MANUAL_CHECKIN',
  KIOSK_CHECKIN = 'KIOSK_CHECKIN',
  
  // Weight Events
  WEIGH_IN = 'WEIGH_IN',
  WEIGH_OUT = 'WEIGH_OUT',
  TARE_RECORDED = 'TARE_RECORDED',
  
  // Inspection Events
  INSPECTION_STARTED = 'INSPECTION_STARTED',
  INSPECTION_PASSED = 'INSPECTION_PASSED',
  CONTAMINATION_DETECTED = 'CONTAMINATION_DETECTED',
  LOAD_REJECTED = 'LOAD_REJECTED',
  
  // Material Events
  UNLOAD_STARTED = 'UNLOAD_STARTED',
  UNLOAD_COMPLETED = 'UNLOAD_COMPLETED',
  MAKE_UP_ASSIGNED = 'MAKE_UP_ASSIGNED',
  MAKE_UP_COMPLETED = 'MAKE_UP_COMPLETED',
  PRODUCT_STAGED = 'PRODUCT_STAGED',
  LOAD_STARTED = 'LOAD_STARTED',
  LOAD_COMPLETED = 'LOAD_COMPLETED',
  
  // Safety Events
  OVERWEIGHT_DETECTED = 'OVERWEIGHT_DETECTED',
  OVERWEIGHT_RESOLVED = 'OVERWEIGHT_RESOLVED',
  SAFETY_HOLD_APPLIED = 'SAFETY_HOLD_APPLIED',
  SAFETY_HOLD_RELEASED = 'SAFETY_HOLD_RELEASED',
  
  // Financial Events
  CHARGE_CALCULATED = 'CHARGE_CALCULATED',
  PAYMENT_RECEIVED = 'PAYMENT_RECEIVED',
  PAYMENT_FAILED = 'PAYMENT_FAILED',
  INVOICE_GENERATED = 'INVOICE_GENERATED',
  
  // Job Events
  JOB_LINKED = 'JOB_LINKED',
  JOB_UPDATED = 'JOB_UPDATED',
  JOB_COMPLETED = 'JOB_COMPLETED',
  
  // Exit Events
  READY_TO_DEPART = 'READY_TO_DEPART',
  VEHICLE_DEPARTED = 'VEHICLE_DEPARTED',
  
  // System Events
  NOTE_ADDED = 'NOTE_ADDED',
  PHOTO_CAPTURED = 'PHOTO_CAPTURED',
  STATUS_CHANGED = 'STATUS_CHANGED'
}
```

### YardOrder Entity

Pre-created or ad-hoc orders that define what should happen during a visit.

```typescript
interface IYardOrder extends DocumentWithMetadata {
  _id: ObjectId
  site: ObjectId
  orderNumber: string
  orderType: EYardOrderType // INBOUND | OUTBOUND
  orderStatus: EYardOrderStatus
  
  // Customer
  contact: ObjectId | IContact
  customerPO?: string
  
  // Material
  items: IYardOrderItem[]
  
  // Scheduling
  scheduledDate?: Date
  expectedVehicle?: {
    registration?: string
    vehicleType?: string
  }
  
  // Linked to visit when truck arrives
  yardVisit?: ObjectId | IYardVisit
  
  // Financial
  paymentType: EPaymentType
  priceList?: ObjectId
  estimatedTotal?: number
  
  // Instructions
  handlingInstructions?: string
  requiresMakeUp?: boolean
  stagingLocation?: string
  
  // Created from
  sourceJobId?: ObjectId // If from Allotrac job allocation
  createdVia: EOrderCreationSource
}

enum EYardOrderType {
  INBOUND = 'INBOUND',     // Material coming in (tip-off)
  OUTBOUND = 'OUTBOUND'     // Material going out (pickup)
}

enum EYardOrderStatus {
  DRAFT = 'DRAFT',
  CONFIRMED = 'CONFIRMED',
  AWAITING_ARRIVAL = 'AWAITING_ARRIVAL',
  IN_PROGRESS = 'IN_PROGRESS',
  COMPLETED = 'COMPLETED',
  CANCELED = 'CANCELED'
}

enum EOrderCreationSource {
  WEIGHBRIDGE = 'WEIGHBRIDGE',    // Created ad-hoc at weighbridge
  KIOSK = 'KIOSK',                // Customer self-service
  POS = 'POS',                    // Walk-in purchase
  WEBAPP = 'WEBAPP',              // Admin pre-created
  API = 'API',                    // External system
  JOB_ALLOCATION = 'JOB_ALLOCATION' // From Allotrac job
}

interface IYardOrderItem {
  item: ObjectId | IItem
  quantity: number
  unit: string
  pricePerUnit?: number
  notes?: string
}
```

### YardCharge Entity

```typescript
interface IYardCharge {
  _id: ObjectId
  chargeType: EYardChargeType
  item?: ObjectId | IItem
  description: string
  quantity: number
  unit: string
  pricePerUnit: number
  totalAmount: number
  taxRate?: number
  taxAmount?: number
  triggeredBy: EYardEventType // Which event created this charge
  timestamp: Date
}

enum EYardChargeType {
  INBOUND_DISPOSAL = 'INBOUND_DISPOSAL',   // Per tonne for tip-off
  OUTBOUND_PRODUCT = 'OUTBOUND_PRODUCT',   // Selling material
  CONTAMINATION_FEE = 'CONTAMINATION_FEE',
  OVERWEIGHT_FEE = 'OVERWEIGHT_FEE',
  HANDLING_FEE = 'HANDLING_FEE',
  ADMIN_FEE = 'ADMIN_FEE'
}
```

### YardPayment Entity

```typescript
interface IYardPayment {
  _id: ObjectId
  amount: number
  paymentMethod: EPaymentMethod
  paymentStatus: EPaymentStatus
  transactionId?: string // From payment provider
  processedAt?: Date
  processedBy?: ObjectId
  metadata?: Record<string, any> // Adyen, Stripe, etc.
}

enum EPaymentMethod {
  CASH = 'CASH',
  CARD = 'CARD',
  EFTPOS = 'EFTPOS',
  ACCOUNT = 'ACCOUNT', // Bill to account
  PREPAID = 'PREPAID'  // Already paid
}

enum EPaymentStatus {
  PENDING = 'PENDING',
  AUTHORIZED = 'AUTHORIZED',
  CAPTURED = 'CAPTURED',
  FAILED = 'FAILED',
  REFUNDED = 'REFUNDED'
}
```

### YardQueue Entity

Real-time view of vehicles currently onsite.

```typescript
interface IYardQueue extends DocumentWithMetadata {
  _id: ObjectId
  site: ObjectId
  name: string // e.g., "Main Weighbridge Queue", "Loader Bay 1 Queue"
  queueType: EYardQueueType
  
  // Current state
  visits: ObjectId[] // Ordered array of YardVisit IDs
  capacity?: number
  estimatedWaitTime?: number // minutes
  
  // Assignment rules
  deviceAssignments?: ObjectId[] // Which devices see this queue
  autoAssignment?: boolean
}

enum EYardQueueType {
  WEIGHBRIDGE_ENTRY = 'WEIGHBRIDGE_ENTRY',
  WEIGHBRIDGE_EXIT = 'WEIGHBRIDGE_EXIT',
  INSPECTION = 'INSPECTION',
  UNLOAD = 'UNLOAD',
  LOAD = 'LOAD',
  MAKE_UP = 'MAKE_UP',
  PAYMENT = 'PAYMENT'
}
```

### YardDevice Entity

Represents physical devices/terminals in the yard.

```typescript
interface IYardDevice extends DocumentWithMetadata {
  _id: ObjectId
  site: ObjectId
  deviceName: string
  deviceType: EYardDeviceType
  deviceIdentifier: string // MAC address, serial, etc.
  
  // Configuration
  config: {
    scaleId?: string // For weighbridges
    printerName?: string
    lprEnabled?: boolean
    offlineMode?: boolean
    autoWeighCapture?: boolean
  }
  
  // State
  isOnline: boolean
  lastHeartbeat?: Date
  currentUser?: ObjectId
  currentQueue?: ObjectId
  
  // Assigned queues this device can see
  assignedQueues: ObjectId[]
  
  // Capabilities
  capabilities: EYardDeviceCapability[]
}

enum EYardDeviceType {
  WEIGHBRIDGE = 'WEIGHBRIDGE',
  LOADER_TABLET = 'LOADER_TABLET',
  KIOSK = 'KIOSK',
  POS = 'POS',
  INSPECTION_TABLET = 'INSPECTION_TABLET'
}

enum EYardDeviceCapability {
  WEIGHT_CAPTURE = 'WEIGHT_CAPTURE',
  LPR = 'LPR',
  PHOTO_CAPTURE = 'PHOTO_CAPTURE',
  SIGNATURE_CAPTURE = 'SIGNATURE_CAPTURE',
  PAYMENT_TERMINAL = 'PAYMENT_TERMINAL',
  RECEIPT_PRINTER = 'RECEIPT_PRINTER',
  LABEL_PRINTER = 'LABEL_PRINTER',
  BARCODE_SCANNER = 'BARCODE_SCANNER',
  QR_SCANNER = 'QR_SCANNER'
}
```

### YardSiteConfig Entity

Site-specific yard configuration.

```typescript
interface IYardSiteConfig extends DocumentWithMetadata {
  _id: ObjectId
  site: ObjectId
  
  // Enabled Apps
  enabledApps: {
    weighbridge: boolean
    loaderYard: boolean
    kiosk: boolean
    pos: boolean
  }
  
  // Weight Configuration
  weightConfig?: {
    defaultUnit: 'kg' | 'tonne'
    requireDualWeigh: boolean // Must weigh in AND out
    tareTolerancePercent: number
    overweightTolerance: number
    autoTareRecall: boolean
    tareExpiryDays?: number
  }
  
  // Inspection Rules
  inspectionConfig?: {
    inspectionRequired: boolean
    photoRequired: boolean
    autoRejectContaminated: boolean
    contaminationTypes: string[]
  }
  
  // Queue Configuration
  queueConfig?: {
    maxQueueLength?: number
    priorityRules: EQueuePriorityRule[]
    estimateWaitTime: boolean
  }
  
  // Payment Configuration
  paymentConfig?: {
    acceptCash: boolean
    acceptCard: boolean
    paymentProvider?: 'ADYEN' | 'STRIPE' | 'TYRO'
    paymentTerminalId?: string
    requirePaymentBeforeDeparture: boolean
  }
  
  // Material Configuration
  materials: {
    inboundMaterials: ObjectId[] // IItem IDs for disposal
    outboundMaterials: ObjectId[] // IItem IDs for sale
  }
  
  // Automation
  automation?: {
    lprEnabled: boolean
    geofenceAutoStatus: boolean
    autoChargeCalculation: boolean
    autoInvoiceGeneration: boolean
  }
  
  // Integration
  integration?: {
    linkAllotracJobs: boolean
    syncToAccounting: boolean
    sendSMSNotifications: boolean
  }
}

enum EQueuePriorityRule {
  FIFO = 'FIFO',                    // First in, first out
  INTERNAL_FIRST = 'INTERNAL_FIRST', // Allotrac fleet priority
  ACCOUNT_FIRST = 'ACCOUNT_FIRST',   // Account customers first
  SCHEDULED_FIRST = 'SCHEDULED_FIRST' // Pre-booked orders first
}
```

---

## Integration with Existing Allotrac Entities

### Job → YardVisit Linking

When an internal Allotrac truck arrives at a yard site for a job:

```typescript
// Existing IJob interface gets extended
interface IJob extends DocumentWithMetadata {
  // ... existing fields ...
  
  yardVisit?: ObjectId | IYardVisit // NEW: Link to yard visit
  actualWeight?: {                   // NEW: Populated by weighbridge
    netWeight: number
    unit: 'kg' | 'tonne'
    weightTicketNumber?: string
    weighedAt?: Date
  }
}
```

**Flow:**
1. Job allocated to vehicle/driver in Allotrac webapp
2. Driver arrives at yard site (geofence or manual)
3. Weighbridge operator/kiosk creates `YardVisit` and links `job._id`
4. Loader sees truck in queue automatically
5. Material loaded, weights captured
6. `YardVisit` completion updates `job.actualWeight` and `job.jobStatus` → `completed`
7. Invoice generated in Allotrac using actual weight

### Vehicle → Yard Integration

```typescript
interface IVehicle extends DocumentWithMetadata {
  // ... existing fields ...
  
  yardInfo?: {
    emptyWeight?: number // Tare weight stored
    lastWeighedAt?: Date
    currentYardVisit?: ObjectId // Currently in yard
  }
}
```

### Contact → Yard Customer

```typescript
interface IContact extends DocumentWithMetadata {
  // ... existing fields ...
  
  yardCustomer?: {
    preferredPaymentMethod?: EPaymentMethod
    requiresPO: boolean
    defaultHandlingInstructions?: string
    preApprovedMaterials?: ObjectId[] // IItem IDs
  }
}
```

### Item → Yard Material

```typescript
interface IItem extends DocumentWithMetadata {
  // ... existing fields ...
  
  yardMaterial?: {
    category: 'INBOUND' | 'OUTBOUND' | 'BOTH'
    requiresInspection: boolean
    handlingInstructions?: string
    handlingType?: EHandlingType
    stagingRequired: boolean
    makeUpLeadTime?: number // minutes
  }
}

enum EHandlingType {
  LOADER = 'LOADER',
  FORKLIFT = 'FORKLIFT',
  MANUAL = 'MANUAL',
  CRANE = 'CRANE',
  CONVEYOR = 'CONVEYOR'
}
```

---

## PART 2: WEIGHBRIDGE & YARD/LOADER APPS

---

## App 1: Weighbridge Application

### Overview

The Weighbridge App is the primary entry/exit control point for the yard. Operators use it to:
- Capture vehicle weights (in/out)
- Check in arriving trucks
- Inspect inbound materials
- Create ad-hoc orders
- Calculate charges
- Manage compliance (overweight, contamination)

**Platform:** Web-based (Next.js SPA) optimized for desktop/tablet at weighbridge terminal.

### User Interface Structure

```
WeighbridgeApp/
├── Dashboard View
│   ├── Active Queue (vehicles onsite)
│   ├── Pending Arrivals (scheduled orders)
│   └── Quick Stats (vehicles/day, avg wait time)
├── Check-In Flow
│   ├── Vehicle Identification (LPR or manual)
│   ├── Visit Type Selection
│   ├── Order Lookup/Creation
│   └── Initial Weight Capture
├── Inspection View
│   ├── Material Type Verification
│   ├── Contamination Check
│   ├── Photo Capture
│   └── Pass/Fail Decision
├── Weigh-Out Flow
│   ├── Select Visit from Queue
│   ├── Final Weight Capture
│   ├── Charge Calculation
│   └── Payment/Account Billing
└── History & Reports
    ├── Visit Search
    ├── Weight Tickets
    └── Daily Summaries
```

### GraphQL Schema - Weighbridge

```typescript
// ============================================
// QUERIES
// ============================================

type Query {
  """Get current queue of vehicles at weighbridge"""
  weighbridgeQueue(
    siteId: ObjectId!
    deviceId: String
  ): [YardVisit!]!
  
  """Search for existing tare weights by registration"""
  vehicleTareWeight(
    registration: String!
    siteId: ObjectId!
  ): VehicleTareWeight
  
  """Get pending scheduled orders for today"""
  pendingYardOrders(
    siteId: ObjectId!
    orderType: YardOrderType
    date: Date
  ): [YardOrder!]!
  
  """Get active visit by registration or visit number"""
  activeYardVisit(
    siteId: ObjectId!
    registration: String
    visitNumber: String
  ): YardVisit
  
  """Search visit history"""
  yardVisitHistory(
    siteId: ObjectId!
    filter: YardVisitFilterInput
    pagination: PaginationInput
  ): YardVisitConnection!
}

type VehicleTareWeight {
  registration: String!
  emptyWeight: Float!
  lastWeighedAt: Date!
  expiresAt: Date
  vehicleType: String
}

// ============================================
// MUTATIONS
// ============================================

type Mutation {
  """Create new yard visit (check-in)"""
  createYardVisit(
    input: CreateYardVisitInput!
  ): CreateYardVisitPayload!
  
  """Record weight measurement"""
  recordWeight(
    input: RecordWeightInput!
  ): RecordWeightPayload!
  
  """Perform inspection on inbound material"""
  performInspection(
    input: PerformInspectionInput!
  ): PerformInspectionPayload!
  
  """Record contamination/rejection"""
  rejectLoad(
    input: RejectLoadInput!
  ): RejectLoadPayload!
  
  """Create ad-hoc yard order during visit"""
  createAdHocYardOrder(
    input: CreateAdHocYardOrderInput!
  ): CreateAdHocYardOrderPayload!
  
  """Calculate and apply charges"""
  calculateYardCharges(
    yardVisitId: ObjectId!
  ): CalculateChargesPayload!
  
  """Complete visit and allow departure"""
  completeYardVisit(
    input: CompleteYardVisitInput!
  ): CompleteYardVisitPayload!
  
  """Handle overweight situation"""
  resolveOverweight(
    input: ResolveOverweightInput!
  ): ResolveOverweightPayload!
}

// ============================================
// INPUT TYPES
// ============================================

input CreateYardVisitInput {
  siteId: ObjectId!
  deviceId: String!
  
  # Vehicle
  registration: String!
  vehicleType: String
  isInternal: Boolean!
  linkedJobId: ObjectId # If internal truck with job
  
  # Driver
  driverName: String
  driverPhone: String
  driverUserId: ObjectId # If internal driver
  
  # Visit Type
  visitType: YardVisitType!
  
  # Orders
  existingOrderId: ObjectId # Link to pre-created order
  
  # Inbound Material (if tipping)
  inboundMaterial: InboundMaterialInput
  
  # Customer
  contactId: ObjectId
  paymentType: PaymentType!
  
  # Initial weight
  initialWeight: Float
  weightUnit: String # 'kg' or 'tonne'
  
  # LPR data
  lprDetected: Boolean
  lprConfidence: Float
  lprPhotoUrl: String
}

input InboundMaterialInput {
  materialTypeId: ObjectId!
  estimatedQuantity: Float
  customerReference: String
}

input RecordWeightInput {
  yardVisitId: ObjectId!
  deviceId: String!
  weight: Float!
  weightUnit: String!
  scaleId: String
  isGross: Boolean! # true = loaded, false = empty
  timestamp: Date
  autoCapture: Boolean # Was it auto-captured from scale?
  photoUrl: String # Photo of weight display
}

input PerformInspectionInput {
  yardVisitId: ObjectId!
  deviceId: String!
  inspectionStatus: InspectionStatus!
  materialTypeId: ObjectId!
  contaminationType: String # If contaminated
  contaminationLevel: String # LOW | MEDIUM | HIGH
  photos: [String!]
  notes: String
  inspectedBy: ObjectId!
}

input RejectLoadInput {
  yardVisitId: ObjectId!
  deviceId: String!
  rejectionReason: String!
  rejectionType: String # CONTAMINATION | WRONG_MATERIAL | OTHER
  applyFee: Boolean
  feeAmount: Float
  photos: [String!]
  notes: String
}

input CreateAdHocYardOrderInput {
  yardVisitId: ObjectId!
  orderType: YardOrderType!
  items: [YardOrderItemInput!]!
  paymentType: PaymentType
  handlingInstructions: String
  requiresMakeUp: Boolean
}

input CompleteYardVisitInput {
  yardVisitId: ObjectId!
  deviceId: String!
  finalWeight: Float
  paymentReceived: Boolean
  paymentDetails: YardPaymentInput
  generateInvoice: Boolean
  completedBy: ObjectId!
}

input YardPaymentInput {
  amount: Float!
  paymentMethod: PaymentMethod!
  transactionId: String
  metadata: JSON
}

// ============================================
// SUBSCRIPTIONS
// ============================================

type Subscription {
  """Real-time queue updates for weighbridge"""
  weighbridgeQueueUpdated(
    siteId: ObjectId!
    deviceId: String
  ): WeighbridgeQueueUpdate!
  
  """Notify when vehicle arrives (LPR detection)"""
  vehicleDetected(
    siteId: ObjectId!
  ): VehicleDetectedEvent!
  
  """Notify when visit status changes"""
  yardVisitStatusChanged(
    siteId: ObjectId!
    yardVisitId: ObjectId
  ): YardVisitStatusChangeEvent!
}

type WeighbridgeQueueUpdate {
  queueId: ObjectId!
  visits: [YardVisit!]!
  queueLength: Int!
  estimatedWaitTime: Int
  lastUpdated: Date!
}

type VehicleDetectedEvent {
  registration: String!
  confidence: Float!
  photoUrl: String
  existingVisit: YardVisit
  existingOrders: [YardOrder!]
  knownVehicle: Boolean
  tareWeight: Float
  detectedAt: Date!
}
```

**Business Logic files continue with weighbridge helpers, loader queue management, make-up workflows, etc. in subsequent sections of the full architecture document...**

---

## App 2: Yard / Loader Application

### Overview

The Yard/Loader App is used by ground crew operating loaders, forklifts, or staging areas. It provides:
- Real-time queue of trucks awaiting service
- Task assignment for loading/unloading
- MAKE UP workflow for staged product
- Actual quantity tracking
- Multi-loader coordination

**Platform:** Progressive Web App (PWA) optimized for rugged tablets in loader cabs.

### User Interface Structure

```
YardLoaderApp/
├── My Queue View
│   ├── Trucks Awaiting Load (prioritized list)
│   ├── Current Task (active truck)
│   └── Completed Today (history)
├── Load Task View
│   ├── Vehicle Details
│   ├── Products to Load
│   ├── Handling Instructions
│   ├── Start/Complete Actions
│   └── Quantity Adjustment
├── MAKE UP View
│   ├── Pending MAKE UP Tasks
│   ├── Material Preparation Workflow
│   ├── Staging Location Selection
│   └── Mark Ready
├── Unload Assist View
│   ├── Inbound Vehicles Needing Help
│   ├── Unload Instructions
│   └── Completion Confirmation
└── Settings & Status
    ├── Loader Identifier
    ├── Offline Queue Sync
    └── Device Pairing
```

### GraphQL Schema - Yard/Loader

```typescript
// ============================================
// QUERIES
// ============================================

type Query {
  """Get loader's assigned queue"""
  loaderQueue(
    siteId: ObjectId!
    deviceId: String!
    loaderId: ObjectId # Operator
  ): [YardVisit!]!
  
  """Get MAKE UP tasks pending"""
  pendingMakeUpTasks(
    siteId: ObjectId!
    deviceId: String!
  ): [MakeUpTask!]!
  
  """Get visit details for loader"""
  yardVisitForLoader(
    yardVisitId: ObjectId!
  ): YardVisit!
}

type MakeUpTask {
  _id: ObjectId!
  yardVisit: YardVisit!
  items: [YardOrderItem!]!
  priority: Int!
  estimatedTime: Int
  handlingInstructions: String
  requiresStagingArea: Boolean
  assignedTo: User
  status: MakeUpStatus!
  createdAt: Date!
}

enum MakeUpStatus {
  PENDING
  IN_PROGRESS
  STAGED
  COMPLETED
}

// ============================================
// MUTATIONS
// ============================================

type Mutation {
  """Start loading a vehicle"""
  startLoading(
    input: StartLoadingInput!
  ): StartLoadingPayload!
  
  """Complete loading"""
  completeLoading(
    input: CompleteLoadingInput!
  ): CompleteLoadingPayload!
  
  """Adjust loaded quantity"""
  adjustLoadedQuantity(
    input: AdjustLoadedQuantityInput!
  ): AdjustLoadedQuantityPayload!
  
  """Start MAKE UP task"""
  startMakeUp(
    input: StartMakeUpInput!
  ): StartMakeUpPayload!
  
  """Complete MAKE UP and stage product"""
  completeMakeUp(
    input: CompleteMakeUpInput!
  ): CompleteMakeUpPayload!
  
  """Mark vehicle unloaded (assist)"""
  completeUnload(
    input: CompleteUnloadInput!
  ): CompleteUnloadPayload!
}

// ============================================
// INPUT TYPES
// ============================================

input StartLoadingInput {
  yardVisitId: ObjectId!
  deviceId: String!
  loaderId: ObjectId!
  loaderEquipmentId: String # e.g., "Loader 1", "Forklift 2"
  estimatedDuration: Int # minutes
}

input CompleteLoadingInput {
  yardVisitId: ObjectId!
  deviceId: String!
  loaderId: ObjectId!
  actualQuantities: [ActualQuantityInput!]
  photos: [String!]
  notes: String
  completedAt: Date
}

input ActualQuantityInput {
  itemId: ObjectId!
  actualQuantity: Float!
  unit: String!
}

input StartMakeUpInput {
  yardVisitId: ObjectId!
  deviceId: String!
  operatorId: ObjectId!
  items: [ObjectId!]!
  estimatedCompletionTime: Int # minutes
}

input CompleteMakeUpInput {
  yardVisitId: ObjectId!
  deviceId: String!
  operatorId: ObjectId!
  stagingArea: String!
  stagingLocationQR: String # QR code of staging bay
  photos: [String!]
  notes: String
  readyForPickup: Boolean!
}

input CompleteUnloadInput {
  yardVisitId: ObjectId!
  deviceId: String!
  operatorId: ObjectId!
  unloadLocation: String!
  photos: [String!]
  notes: String
}

// ============================================
// SUBSCRIPTIONS
// ============================================

type Subscription {
  """Real-time loader queue updates"""
  loaderQueueUpdated(
    siteId: ObjectId!
    deviceId: String!
  ): LoaderQueueUpdate!
  
  """New task assigned to loader"""
  newLoadTaskAssigned(
    siteId: ObjectId!
    loaderId: ObjectId!
  ): LoadTaskAssignedEvent!
}

type LoaderQueueUpdate {
  queue: [YardVisit!]!
  queueLength: Int!
  estimatedWorkload: Int # Total minutes
  lastUpdated: Date!
}

type LoadTaskAssignedEvent {
  yardVisit: YardVisit!
  priority: Int!
  estimatedDuration: Int
  assignedAt: Date!
}
```

---

## App 3: Kiosk Application

### Overview

The Kiosk App provides a **self-service interface** for truck drivers arriving at the site. It enables:
- Order lookup by reference/PO number
- Arrival confirmation and check-in
- Digital signature capture
- Payment processing (pre-pay or deposit)
- Docket/receipt printing
- Real-time queue position display

**Platform:** Web application optimized for touchscreen kiosks at site entrance gates.

### User Interface Structure

```
YardKioskApp/
├── Welcome Screen
│   ├── Language Selection
│   ├── "I have an order" button
│   └── "Walk-in purchase" button
│
├── Order Lookup View
│   ├── Search by Reference/PO
│   ├── Search by Vehicle Registration
│   ├── Order Preview Card
│   │   ├── Customer name
│   │   ├── Order type (INBOUND/OUTBOUND/EXCHANGE)
│   │   ├── Expected material/product
│   │   ├── Estimated charges
│   │   └── Payment terms
│   └── Confirm Order button
│
├── Driver Details View
│   ├── Driver Name Input
│   ├── License Number Input
│   ├── Contact Phone Input
│   ├── Company/Carrier Input
│   └── Signature Capture Canvas
│
├── Payment View (if pre-payment required)
│   ├── Amount Due Display
│   ├── Payment Method Selection
│   │   ├── Card (Adyen terminal integration)
│   │   ├── Cash (redirect to POS)
│   │   └── Account (if authorized)
│   ├── Payment Terminal Interface
│   └── Receipt Printing
│
├── Queue Display View
│   ├── Your position: X of Y
│   ├── Estimated wait time
│   ├── Next steps instructions
│   └── Site map with directions
│
└── Walk-in Purchase Flow
    ├── Product Selection
    ├── Quantity Input
    ├── Payment
    └── Collection Instructions
```

### GraphQL Schema - Kiosk

```graphql
# Queries
type Query {
  # Look up existing order by reference
  lookupYardOrder(
    orderReference: String
    vehicleRegistration: String
  ): YardOrder
  
  # Get available products for walk-in purchase
  availableYardProducts(
    siteId: ObjectId!
    productType: EOutboundMaterialType
  ): [YardProduct!]!
  
  # Get current queue position for a visit
  queuePosition(
    yardVisitId: ObjectId!
  ): QueuePosition!
}

# Mutations
type Mutation {
  # Check in via kiosk with order
  kioskCheckIn(input: KioskCheckInInput!): YardVisit!
  
  # Create walk-in purchase order
  createWalkInOrder(input: WalkInOrderInput!): YardOrder!
  
  # Process kiosk payment
  processKioskPayment(input: KioskPaymentInput!): YardPayment!
  
  # Capture driver signature
  captureDriverSignature(
    yardVisitId: ObjectId!
    signatureData: String!
  ): YardVisit!
}

# Subscriptions
type Subscription {
  # Queue position updates for a specific visit
  queuePositionUpdated(yardVisitId: ObjectId!): QueuePosition!
}

# Input Types
input KioskCheckInInput {
  orderId: ObjectId # Existing order ID
  vehicleId: ObjectId!
  vehicleRegistration: String!
  driverName: String!
  driverLicense: String
  driverPhone: String
  carrierName: String
  signatureData: String
  kioskDeviceId: ObjectId!
}

input WalkInOrderInput {
  customerName: String!
  customerPhone: String!
  customerEmail: String
  vehicleId: ObjectId
  vehicleRegistration: String!
  items: [WalkInOrderItemInput!]!
  paymentMethod: EPaymentMethod!
}

input WalkInOrderItemInput {
  itemId: ObjectId!
  quantity: Float!
  unit: EMeasurementType!
}

input KioskPaymentInput {
  yardVisitId: ObjectId
  orderId: ObjectId
  amount: Float!
  paymentMethod: EPaymentMethod!
  cardTerminalId: String
  transactionReference: String
}

# Types
type YardProduct {
  _id: ObjectId!
  item: IItem!
  displayName: String!
  description: String
  pricePerUnit: Float!
  unit: EMeasurementType!
  availableQuantity: Float
  minOrderQuantity: Float
  category: String
  imageUrl: String
}

type QueuePosition {
  yardVisitId: ObjectId!
  position: Int!
  totalInQueue: Int!
  estimatedWaitMinutes: Int
  currentlyServing: String
  nextSteps: String!
}
```

### Business Logic - Kiosk

```typescript
// graph-api/src/entities/yardVisits/kioskHelpers.ts

export async function lookupOrderForKiosk(
  orderReference: string,
  vehicleRegistration: string,
  context: CustomContext
): Promise<IYardOrder | null> {
  // Find order by reference or vehicle registration
  // Validate order is not already checked in
  // Return order with pre-populated details
}

export async function kioskCheckIn(
  input: KioskCheckInInput,
  context: CustomContext
): Promise<IYardVisit> {
  // Create YardVisit from kiosk input
  // Link to existing order if provided
  // Record VEHICLE_ARRIVED event with kiosk device
  // Capture driver signature
  // Calculate initial charges if order exists
  // Add to appropriate queue (weighbridge or loader)
  // Return visit with queue position
}

export async function createWalkInOrder(
  input: WalkInOrderInput,
  context: CustomContext
): Promise<IYardOrder> {
  // Create ad-hoc order for walk-in customer
  // Validate product availability
  // Calculate charges based on pricing
  // Create contact if new customer
  // Return order ready for processing
}

export async function processKioskPayment(
  input: KioskPaymentInput,
  context: CustomContext
): Promise<IYardPayment> {
  // Integrate with Adyen payment terminal
  // Create payment record linked to visit/order
  // Record PAYMENT_RECEIVED event
  // Update visit status if fully paid
  // Return payment confirmation
}

export async function getQueuePosition(
  yardVisitId: ObjectId,
  context: CustomContext
): Promise<QueuePosition> {
  // Fetch current queue for visit type
  // Calculate position based on arrival time and priority
  // Estimate wait time based on average service time
  // Return queue position data
}
```

---

## App 4: POS (Point of Sale) Application

### Overview

The POS App is used by **yard office staff** for walk-in customers who need assistance or prefer personal service. It provides:
- Walk-in purchase order creation
- Payment processing (all methods)
- Receipt/docket printing
- Customer account lookup
- Manual order entry
- Coordination with loader assignments

**Platform:** Next.js web application optimized for desktop/laptop in yard office.

### User Interface Structure

```
YardPOSApp/
├── Home Dashboard
│   ├── Quick Actions
│   │   ├── New Walk-in Sale
│   │   ├── New Disposal Drop-off
│   │   ├── Look up Order
│   │   └── View Queue
│   ├── Today's Transactions
│   └── Active Customers Onsite
│
├── Walk-in Sale View
│   ├── Customer Search/Create
│   │   ├── Search by name/phone
│   │   ├── Select existing contact
│   │   └── Create new customer form
│   ├── Vehicle Entry
│   │   ├── Registration plate input (with LPR suggestion)
│   │   ├── Vehicle type selection
│   │   └── Tare weight lookup
│   ├── Product Selection
│   │   ├── Product catalog grid
│   │   ├── Quantity input
│   │   ├── Unit selection
│   │   ├── Price override (with permissions)
│   │   └── Add to cart
│   ├── Order Summary
│   │   ├── Line items
│   │   ├── Subtotal
│   │   ├── Tax breakdown
│   │   ├── Total
│   │   └── Notes/Instructions field
│   └── Payment Section
│       ├── Payment method tabs
│       ├── Cash drawer integration
│       ├── EFTPOS terminal integration
│       ├── Account lookup
│       └── Split payment support
│
├── Disposal Drop-off View
│   ├── Customer/Vehicle Entry
│   ├── Inbound Material Selection
│   ├── Estimated Weight Input
│   ├── Contamination Check Notes
│   ├── Pre-payment/Deposit Collection
│   └── Issue Disposal Docket
│
├── Order Lookup View
│   ├── Search Filters (date, customer, reference)
│   ├── Order List
│   ├── Order Details Panel
│   │   ├── Order info
│   │   ├── Visit timeline
│   │   ├── Payments history
│   │   └── Actions (reprint, refund, amend)
│   └── Visit Status Tracker
│
├── Loader Coordination View
│   ├── Pending Load Requests
│   ├── Assign to Loader
│   ├── Priority Override
│   └── Special Instructions Entry
│
└── End of Day View
    ├── Cash drawer reconciliation
    ├── Payment summary by method
    ├── Unfinished visits report
    └── Close shift
```

### GraphQL Schema - POS

```graphql
# Queries
type Query {
  # Search for customers
  searchYardCustomers(
    searchTerm: String!
    limit: Int
  ): [IContact!]!
  
  # Get product catalog for POS
  yardProductCatalog(
    siteId: ObjectId!
    category: String
  ): [YardProduct!]!
  
  # Get payment summary for shift
  shiftPaymentSummary(
    deviceId: ObjectId!
    shiftStart: Date!
  ): PaymentSummary!
  
  # Get unfinished visits for shift close
  unfinishedVisits(
    siteId: ObjectId!
    startDate: Date!
  ): [YardVisit!]!
}

# Mutations
type Mutation {
  # Create walk-in sale via POS
  createPOSWalkInSale(input: POSWalkInSaleInput!): YardVisitWithOrder!
  
  # Create disposal drop-off via POS
  createPOSDisposalDropOff(input: POSDisposalInput!): YardVisit!
  
  # Process POS payment
  processPOSPayment(input: POSPaymentInput!): YardPayment!
  
  # Assign load task to specific loader
  assignLoadTask(
    yardVisitId: ObjectId!
    loaderId: ObjectId!
    priority: Int
    instructions: String
  ): YardVisit!
  
  # Override price (with permission check)
  overrideItemPrice(
    orderId: ObjectId!
    itemId: ObjectId!
    newPrice: Float!
    reason: String!
  ): YardOrder!
  
  # Reprint docket/receipt
  reprintDocket(
    yardVisitId: ObjectId!
    printerDeviceId: ObjectId!
  ): Boolean!
  
  # Process refund
  processRefund(
    paymentId: ObjectId!
    amount: Float!
    reason: String!
  ): YardPayment!
  
  # Close shift
  closeShift(input: CloseShiftInput!): ShiftSummary!
}

# Input Types
input POSWalkInSaleInput {
  customerId: ObjectId # Existing customer
  newCustomer: NewCustomerInput # Or create new
  vehicleId: ObjectId
  vehicleRegistration: String!
  driverName: String
  items: [OrderItemInput!]!
  paymentMethod: EPaymentMethod!
  paymentAmount: Float
  notes: String
  posDeviceId: ObjectId!
}

input NewCustomerInput {
  name: String!
  phone: String!
  email: String
  address: AddressInput
  accountType: EAccountType
}

input POSDisposalInput {
  customerId: ObjectId
  newCustomer: NewCustomerInput
  vehicleId: ObjectId!
  vehicleRegistration: String!
  driverName: String!
  inboundMaterialType: EInboundMaterialType!
  estimatedWeight: Float
  prePaymentAmount: Float
  paymentMethod: EPaymentMethod
  posDeviceId: ObjectId!
}

input POSPaymentInput {
  yardVisitId: ObjectId
  orderId: ObjectId
  amount: Float!
  paymentMethod: EPaymentMethod!
  cardTransactionId: String
  cashReceived: Float
  changeGiven: Float
  splitPayments: [SplitPaymentInput!]
  posDeviceId: ObjectId!
}

input SplitPaymentInput {
  amount: Float!
  method: EPaymentMethod!
  transactionId: String
}

input CloseShiftInput {
  deviceId: ObjectId!
  shiftStart: Date!
  shiftEnd: Date!
  cashOnHand: Float!
  notes: String
}

# Types
type YardVisitWithOrder {
  visit: YardVisit!
  order: YardOrder!
  payment: YardPayment
  queuePosition: QueuePosition!
}

type PaymentSummary {
  totalCash: Float!
  totalCard: Float!
  totalAccount: Float!
  transactionCount: Int!
  refundTotal: Float!
  netTotal: Float!
  paymentsByMethod: [PaymentMethodTotal!]!
}

type PaymentMethodTotal {
  method: EPaymentMethod!
  total: Float!
  count: Int!
}

type ShiftSummary {
  deviceId: ObjectId!
  shiftStart: Date!
  shiftEnd: Date!
  paymentSummary: PaymentSummary!
  visitCount: Int!
  unfinishedVisits: [YardVisit!]!
  cashVariance: Float # Difference between expected and actual cash
}
```

### Business Logic - POS

```typescript
// graph-api/src/entities/yardVisits/posHelpers.ts

export async function createPOSWalkInSale(
  input: POSWalkInSaleInput,
  context: CustomContext
): Promise<{ visit: IYardVisit; order: IYardOrder; payment?: IYardPayment }> {
  // Create or validate customer contact
  // Create YardOrder with OUTBOUND type
  // Calculate charges based on product pricing
  // Create YardVisit linked to order
  // Record VEHICLE_ARRIVED event from POS device
  // Process payment if provided
  // Add to loader queue
  // Return visit, order, and payment
}

export async function createPOSDisposalDropOff(
  input: POSDisposalInput,
  context: CustomContext
): Promise<IYardVisit> {
  // Create or validate customer
  // Create YardOrder with INBOUND type
  // Estimate disposal charges
  // Process pre-payment/deposit if provided
  // Create YardVisit linked to order
  // Add to weighbridge queue
  // Return visit
}

export async function processPOSPayment(
  input: POSPaymentInput,
  context: CustomContext
): Promise<IYardPayment> {
  // Validate visit or order exists
  // Handle split payments if provided
  // Integrate with cash drawer and EFTPOS terminal
  // Create YardPayment record(s)
  // Record PAYMENT_RECEIVED event
  // Update visit paymentStatus
  // Trigger receipt printing
  // Return payment confirmation
}

export async function assignLoadTask(
  yardVisitId: ObjectId,
  loaderId: ObjectId,
  priority: number,
  instructions: string,
  context: CustomContext
): Promise<IYardVisit> {
  // Validate visit is ready for loading
  // Assign to specific loader's queue
  // Set priority level
  // Add special instructions
  // Record ASSIGNED_TO_LOADER event
  // Notify loader app via subscription
  // Return updated visit
}

export async function overrideItemPrice(
  orderId: ObjectId,
  itemId: ObjectId,
  newPrice: number,
  reason: string,
  context: CustomContext
): Promise<IYardOrder> {
  // Check user has OVERRIDE_PRICE permission
  // Update order item pricing
  // Record price override in order audit log
  // Recalculate order totals
  // Return updated order
}

export async function closeShift(
  input: CloseShiftInput,
  context: CustomContext
): Promise<ShiftSummary> {
  // Calculate shift payment summary
  // Compare expected cash vs actual cash on hand
  // Generate list of unfinished visits
  // Create shift close record
  // Lock POS device for shift change
  // Return shift summary for review
}
```

---

## Part 4: Integration Patterns & Infrastructure

### Integration with Allotrac Core System

The Yard Operations platform integrates seamlessly with the existing Allotrac core entities through GraphQL and shared database models.

#### IJob Integration

**Extended Fields:**
```typescript
// graph-api/src/entities/jobs/interface.ts
interface IJob {
  // ... existing IJob fields
  
  // Yard Operations Integration
  yardVisit?: ObjectId            // Link to YardVisit if job originated from yard
  actualWeight?: {                // Actual weight captured at weighbridge
    gross?: number
    tare?: number
    net?: number
    unit: EMeasurementType
    weighedAt?: Date
  }
  yardCharges?: ObjectId[]        // YardCharges applied to this job
}
```

**When to Create Jobs from Yard Visits:**
- OUTBOUND visits with purchased products → Create delivery job
- INBOUND visits with accepted disposal → Create disposal job
- Job creation happens at visit completion
- Job links back to YardVisit for audit trail

#### IVehicle Integration

**Extended Fields:**
```typescript
// graph-api/src/entities/vehicles/interface.ts
interface IVehicle {
  // ... existing IVehicle fields
  
  // Yard Operations Integration
  yardInfo?: {
    emptyWeight?: number          // Known tare weight for faster processing
    emptyWeightUnit?: EMeasurementType
    lastWeighedAt?: Date
    frequentVisitor: boolean      // Flag for priority handling
    currentYardVisit?: ObjectId   // Current active visit (if onsite)
    lastYardVisit?: ObjectId      // Most recent completed visit
    visitCount: number            // Total visits to yard
  }
}
```

**Vehicle Recognition Flow:**
- LPR (License Plate Recognition) detects vehicle
- Lookup vehicle by registration in IVehicle collection
- Auto-populate vehicle details and tare weight
- Create vehicle if new (during check-in)

#### IContact Integration

**Extended Fields:**
```typescript
// graph-api/src/entities/contacts/interface.ts
interface IContact {
  // ... existing IContact fields
  
  // Yard Operations Integration
  yardCustomer?: {
    accountType: EAccountType       // CASH, ACCOUNT, PRE_PAY
    creditLimit?: number
    currentBalance?: number
    defaultPaymentMethod?: EPaymentMethod
    requiresWeighbridgeInspection: boolean
    allowedProducts?: ObjectId[]    // Restricted product list
    allowedMaterials?: EInboundMaterialType[]
    priceOverrides?: {              // Custom pricing per item
      itemId: ObjectId
      customPrice: number
    }[]
  }
}
```

**Customer Account Management:**
- Account customers can defer payment
- Credit limit enforced at checkout
- Monthly statement generation
- Payment terms integration with invoicing

#### IItem Integration

**Extended Fields:**
```typescript
// graph-api/src/entities/items/interface.ts
interface IItem {
  // ... existing IItem fields
  
  // Yard Operations Integration
  yardMaterial?: {
    isYardProduct: boolean          // Available for walk-in purchase
    isAcceptedMaterial: boolean     // Can be accepted as inbound disposal
    handlingType: EHandlingType     // BULK, BAGGED, CONTAINERIZED, LIQUID
    loadingMethod: ELoadingMethod   // LOADER, CONVEYOR, MANUAL, PUMP
    requiresInspection: boolean
    contaminationThreshold?: number // % contamination allowed
    disposalFeePerUnit?: number     // Inbound disposal charge
    minimumOrderQuantity?: number
    maximumOrderQuantity?: number
    stockOnHand?: number            // Yard inventory level
  }
}
```

**Material Management:**
- Products available for sale (OUTBOUND)
- Materials accepted for disposal (INBOUND)
- Dynamic pricing based on market rates
- Stock level tracking for inventory

### Real-Time Communication Architecture

#### Redis Pub/Sub Implementation

**Event Publishing Pattern:**
```typescript
// graph-api/src/entities/yardVisits/eventPublisher.ts

import { publishDataToRedis } from '../../resolvers/resolverMiddleware'
import { YARD_VISIT_COLLECTION_NAME } from './interface'

export enum YardEventChannel {
  VISIT_UPDATED = 'yardVisit.updated',
  QUEUE_CHANGED = 'yardQueue.changed',
  WEIGHT_RECORDED = 'yardVisit.weight',
  PAYMENT_RECEIVED = 'yardVisit.payment',
  LOAD_ASSIGNED = 'yardVisit.loadAssigned',
}

export async function publishYardVisitUpdate(
  yardVisit: IYardVisit,
  context: CustomContext,
  eventType: YardEventChannel
): Promise<void> {
  const channel = `${context.tenantId}.${eventType}`
  
  await publishDataToRedis(channel, {
    visitId: yardVisit._id,
    siteId: yardVisit.site,
    visitStatus: yardVisit.visitStatus,
    paymentStatus: yardVisit.paymentStatus,
    currentQueue: yardVisit.currentQueue,
    timestamp: new Date(),
  })
}

export async function publishQueueUpdate(
  queue: IYardQueue,
  context: CustomContext
): Promise<void> {
  const channel = `${context.tenantId}.${YardEventChannel.QUEUE_CHANGED}`
  
  await publishDataToRedis(channel, {
    queueId: queue._id,
    queueType: queue.queueType,
    visitsInQueue: queue.visits.length,
    currentCapacity: queue.currentCapacity,
    maxCapacity: queue.maxCapacity,
    estimatedWaitMinutes: queue.estimatedWaitMinutes,
    timestamp: new Date(),
  })
}
```

**GraphQL Subscription Resolvers:**
```typescript
// graph-api/src/entities/yardVisits/subscriptions.ts

import { withFilter } from 'graphql-subscriptions'
import { pubsub } from '../../server/pubsub'

export const yardVisitSubscriptions = {
  yardVisitStatusChanged: {
    subscribe: withFilter(
      () => pubsub.asyncIterator(['YARD_VISIT_UPDATED']),
      (payload, variables, context) => {
        // Filter by site access
        if (!context.user.sites.includes(payload.siteId)) {
          return false
        }
        // Filter by specific visit if requested
        if (variables.yardVisitId) {
          return payload.visitId.equals(variables.yardVisitId)
        }
        return true
      }
    ),
  },
  
  weighbridgeQueueUpdated: {
    subscribe: withFilter(
      () => pubsub.asyncIterator(['QUEUE_CHANGED']),
      (payload, variables, context) => {
        // Only weighbridge queue updates
        return (
          payload.queueType === EQueueType.WEIGHBRIDGE &&
          context.user.sites.includes(payload.siteId)
        )
      }
    ),
  },
  
  loaderQueueUpdated: {
    subscribe: withFilter(
      () => pubsub.asyncIterator(['QUEUE_CHANGED']),
      (payload, variables, context) => {
        // Filter by specific loader if provided
        if (variables.loaderId) {
          return payload.assignedLoaderId?.equals(variables.loaderId)
        }
        return payload.queueType === EQueueType.LOADER
      }
    ),
  },
}
```

#### Multi-Device Coordination Pattern

**Scenario: Truck Progresses Through Yard**

1. **Kiosk Check-In:**
   - Creates YardVisit
   - Publishes `VEHICLE_ARRIVED` event
   - Redis pub/sub notifies all connected devices

2. **Weighbridge Tablet Receives:**
   - GraphQL subscription triggers UI update
   - New vehicle appears in weighbridge queue
   - Operator sees real-time notification

3. **Weighbridge Operator Weighs:**
   - Records gross weight via mutation
   - Publishes `WEIGH_IN` event
   - Updates YardVisit status to `AWAITING_LOAD`

4. **Loader Tablet Receives:**
   - GraphQL subscription adds truck to loader queue
   - Loader sees new load task
   - Queue position auto-calculated

5. **Loader Completes Loading:**
   - Marks load complete via mutation
   - Publishes `LOAD_COMPLETED` event
   - Updates YardVisit status to `READY_TO_DEPART`

6. **Weighbridge Second Weight:**
   - Records tare weight
   - Calculates net weight automatically
   - Publishes `WEIGH_OUT` event
   - Updates YardVisit status to `COMPLETED`

7. **POS System Receives:**
   - Real-time payment status update
   - Invoice auto-generated if account customer
   - Receipt ready for printing

### Offline-First Strategy

#### Service Worker Configuration

**Webapp (Next.js) PWA Setup:**
```javascript
// webapp/next.config.js
const withPWA = require('next-pwa')({
  dest: 'public',
  register: true,
  skipWaiting: true,
  disable: process.env.NODE_ENV === 'development',
  runtimeCaching: [
    {
      urlPattern: /^https:\/\/api\.allotrac\.io\/graphql$/,
      handler: 'NetworkFirst',
      options: {
        cacheName: 'graphql-cache',
        expiration: {
          maxEntries: 100,
          maxAgeSeconds: 60 * 5, // 5 minutes
        },
        networkTimeoutSeconds: 10,
      },
    },
    {
      urlPattern: /^https:\/\/.*\.amazonaws\.com\/.*/,
      handler: 'CacheFirst',
      options: {
        cacheName: 'aws-s3-cache',
        expiration: {
          maxEntries: 50,
          maxAgeSeconds: 60 * 60 * 24 * 30, // 30 days
        },
      },
    },
  ],
})

module.exports = withPWA({
  // ... Next.js config
})
```

**Mobile Loader App (React Native) Offline Queue:**
```typescript
// mobile/reactNativeWrapper/src/lib/offlineQueue.ts

import AsyncStorage from '@react-native-async-storage/async-storage'
import NetInfo from '@react-native-community/netinfo'

interface QueuedMutation {
  id: string
  mutation: string
  variables: any
  timestamp: Date
  retryCount: number
}

class OfflineQueue {
  private queue: QueuedMutation[] = []
  private isOnline: boolean = true
  
  async initialize() {
    // Load pending mutations from storage
    const stored = await AsyncStorage.getItem('offline_queue')
    if (stored) {
      this.queue = JSON.parse(stored)
    }
    
    // Monitor network status
    NetInfo.addEventListener(state => {
      this.isOnline = state.isConnected
      if (this.isOnline) {
        this.processPendingMutations()
      }
    })
  }
  
  async enqueueMutation(mutation: string, variables: any) {
    const item: QueuedMutation = {
      id: `${Date.now()}_${Math.random()}`,
      mutation,
      variables,
      timestamp: new Date(),
      retryCount: 0,
    }
    
    this.queue.push(item)
    await this.saveQueue()
    
    if (this.isOnline) {
      await this.processPendingMutations()
    }
  }
  
  async processPendingMutations() {
    while (this.queue.length > 0 && this.isOnline) {
      const item = this.queue[0]
      
      try {
        await apolloClient.mutate({
          mutation: item.mutation,
          variables: item.variables,
        })
        
        // Success - remove from queue
        this.queue.shift()
        await this.saveQueue()
      } catch (error) {
        item.retryCount++
        
        if (item.retryCount > 3) {
          // Failed too many times - log error
          console.error('Mutation failed after 3 retries:', item)
          this.queue.shift() // Remove from queue
        } else {
          // Will retry on next connection
          break
        }
      }
    }
  }
  
  private async saveQueue() {
    await AsyncStorage.setItem('offline_queue', JSON.stringify(this.queue))
  }
}

export const offlineQueue = new OfflineQueue()
```

**Critical Operations for Offline:**
- Recording weights (cached locally, synced when online)
- Completing load tasks (queue for sync)
- Capturing signatures (stored as base64, uploaded later)
- Payment collection (requires online for card, cash can be queued)

### Payment Integration

#### Adyen Terminal Integration

**POS & Kiosk Card Payment:**
```typescript
// graph-api/src/services/adyen/terminalPayment.ts

import { Client, Terminal } from '@adyen/api-library'

export class AdyenTerminalService {
  private terminal: Terminal
  
  constructor(context: CustomContext) {
    const client = new Client({
      apiKey: process.env.ADYEN_API_KEY,
      environment: process.env.ADYEN_ENVIRONMENT,
    })
    this.terminal = new client.terminal()
  }
  
  async processPayment(
    amount: number,
    currency: string,
    terminalId: string,
    reference: string
  ): Promise<PaymentResult> {
    const paymentRequest = {
      SaleToPOIRequest: {
        MessageHeader: {
          MessageClass: 'Service',
          MessageCategory: 'Payment',
          MessageType: 'Request',
          ServiceID: reference,
          SaleID: 'YardPOS',
          POIID: terminalId,
        },
        PaymentRequest: {
          SaleData: {
            SaleTransactionID: {
              TransactionID: reference,
              TimeStamp: new Date().toISOString(),
            },
          },
          PaymentTransaction: {
            AmountsReq: {
              Currency: currency,
              RequestedAmount: amount,
            },
          },
        },
      },
    }
    
    const response = await this.terminal.sync(paymentRequest)
    
    return {
      success: response.SaleToPOIResponse.PaymentResponse.Response.Result === 'Success',
      transactionId: response.SaleToPOIResponse.PaymentResponse.POIData.POITransactionID.TransactionID,
      authCode: response.SaleToPOIResponse.PaymentResponse.PaymentResult.PaymentAcquirerData.AcquirerTransactionID,
      cardMask: response.SaleToPOIResponse.PaymentResponse.PaymentResult.PaymentInstrumentData.CardData.MaskedPAN,
    }
  }
}
```

**Payment Flow with Retry Logic:**
```typescript
// graph-api/src/entities/yardPayments/helpers.ts

export async function processCardPayment(
  yardVisitId: ObjectId,
  amount: number,
  terminalId: string,
  context: CustomContext
): Promise<IYardPayment> {
  const adyenService = new AdyenTerminalService(context)
  const reference = `YARD-${yardVisitId.toString()}`
  
  let attempt = 0
  let paymentResult: PaymentResult | null = null
  
  while (attempt < 3 && !paymentResult?.success) {
    try {
      paymentResult = await adyenService.processPayment(
        amount,
        'AUD',
        terminalId,
        reference
      )
      
      if (paymentResult.success) {
        // Create YardPayment record
        const payment = await YardPaymentModel.create({
          yardVisit: yardVisitId,
          amount,
          paymentMethod: EPaymentMethod.CARD,
          paymentStatus: EPaymentStatus.COMPLETED,
          transactionId: paymentResult.transactionId,
          authCode: paymentResult.authCode,
          cardMask: paymentResult.cardMask,
          processedAt: new Date(),
          processedBy: context.user._id,
          site: context.site._id,
        })
        
        // Update visit payment status
        await updateVisitPaymentStatus(yardVisitId, context)
        
        // Publish payment event
        await publishYardVisitUpdate(
          await YardVisitModel.findById(yardVisitId),
          context,
          YardEventChannel.PAYMENT_RECEIVED
        )
        
        return payment
      }
    } catch (error) {
      attempt++
      if (attempt >= 3) {
        throw new Error(`Payment failed after ${attempt} attempts: ${error.message}`)
      }
      // Wait before retry
      await new Promise(resolve => setTimeout(resolve, 2000))
    }
  }
  
  throw new Error('Payment processing failed')
}
```

### Hardware Integration Patterns

#### Weighbridge Integration

**Serial Port Communication:**
```typescript
// graph-api/src/services/weighbridge/serialReader.ts

import SerialPort from 'serialport'
import Readline from '@serialport/parser-readline'

export class WeighbridgeReader {
  private port: SerialPort
  private parser: Readline
  
  constructor(portPath: string, baudRate: number = 9600) {
    this.port = new SerialPort(portPath, { baudRate })
    this.parser = this.port.pipe(new Readline({ delimiter: '\r\n' }))
  }
  
  async readWeight(): Promise<WeightReading> {
    return new Promise((resolve, reject) => {
      const timeout = setTimeout(() => {
        reject(new Error('Weight reading timeout'))
      }, 10000)
      
      this.parser.once('data', (data: string) => {
        clearTimeout(timeout)
        
        // Parse weight data (format varies by manufacturer)
        // Example: "ST,GS,+00012345 kg"
        const match = data.match(/([+-]?\d+\.?\d*)\s*(kg|lb|t)/)
        
        if (match) {
          resolve({
            value: parseFloat(match[1]),
            unit: match[2] as 'kg' | 'lb' | 't',
            isStable: data.startsWith('ST'),
            timestamp: new Date(),
          })
        } else {
          reject(new Error(`Invalid weight data: ${data}`))
        }
      })
    })
  }
  
  close() {
    this.port.close()
  }
}
```

**Auto-Weight Capture GraphQL Mutation:**
```typescript
// graph-api/src/entities/yardVisits/weighbridgeHelpers.ts

export async function autoRecordWeight(
  yardVisitId: ObjectId,
  weighbridgeDeviceId: ObjectId,
  context: CustomContext
): Promise<IYardVisit> {
  // Get device configuration
  const device = await YardDeviceModel.findById(weighbridgeDeviceId)
  if (!device || device.deviceType !== EDeviceType.WEIGHBRIDGE) {
    throw new Error('Invalid weighbridge device')
  }
  
  // Read from weighbridge
  const reader = new WeighbridgeReader(
    device.config.serialPort,
    device.config.baudRate
  )
  
  try {
    const weightReading = await reader.readWeight()
    
    if (!weightReading.isStable) {
      throw new Error('Weight not stable - please ensure vehicle is stationary')
    }
    
    // Record weight in visit
    return await recordWeight({
      yardVisitId,
      weightType: determineWeightType(yardVisitId), // GROSS or TARE
      value: weightReading.value,
      unit: weightReading.unit,
      deviceId: weighbridgeDeviceId,
    }, context)
    
  } finally {
    reader.close()
  }
}
```

#### LPR (License Plate Recognition) Integration

**Camera Feed Processing:**
```typescript
// graph-api/src/services/lpr/plateRecognition.ts

import axios from 'axios'

export class LPRService {
  private apiKey: string
  
  constructor() {
    this.apiKey = process.env.LPR_API_KEY
  }
  
  async recognizePlate(imageBase64: string): Promise<LPRResult> {
    const response = await axios.post(
      'https://api.platerecognizer.com/v1/plate-reader/',
      {
        upload: imageBase64,
        regions: ['au', 'nz'], // Australia & New Zealand
      },
      {
        headers: {
          'Authorization': `Token ${this.apiKey}`,
        },
      }
    )
    
    if (response.data.results && response.data.results.length > 0) {
      const plate = response.data.results[0]
      
      return {
        plate: plate.plate.toUpperCase(),
        confidence: plate.score,
        region: plate.region.code,
        imageUrl: await this.uploadToS3(imageBase64),
      }
    }
    
    return null
  }
  
  private async uploadToS3(imageBase64: string): Promise<string> {
    // Upload LPR image to S3 for audit trail
    // ... S3 upload logic
  }
}
```

**Auto Vehicle Detection Subscription:**
```graphql
type Subscription {
  # Triggered when LPR camera detects vehicle
  vehicleDetected(
    weighbridgeId: ObjectId!
  ): VehicleDetectionEvent!
}

type VehicleDetectionEvent {
  registration: String!
  confidence: Float!
  imageUrl: String!
  existingVehicle: IVehicle
  existingVisit: YardVisit
  suggestedAction: String! # "CHECK_IN", "WEIGH_IN", "WEIGH_OUT"
}
```

### Database Schema & Indexes

**Critical Indexes for Performance:**
```typescript
// graph-api/src/entities/yardVisits/schema.ts

YardVisitSchema.index({ site: 1, visitStatus: 1, createdAt: -1 })
YardVisitSchema.index({ site: 1, 'vehicle._id': 1, createdAt: -1 })
YardVisitSchema.index({ site: 1, visitDate: -1 })
YardVisitSchema.index({ site: 1, paymentStatus: 1 })
YardVisitSchema.index({ currentQueue: 1 }, { sparse: true })

// Compound index for queue queries
YardVisitSchema.index({ 
  site: 1, 
  visitStatus: 1, 
  currentQueue: 1,
  'events.eventType': 1 
})
```

**Query Optimization Example:**
```typescript
// Efficient queue lookup with minimal data transfer
export async function getWeighbridgeQueue(
  siteId: ObjectId,
  context: CustomContext
): Promise<YardVisit[]> {
  return await YardVisitModel
    .find({
      site: siteId,
      visitStatus: { $in: ['AWAITING_WEIGH_IN', 'AWAITING_WEIGH_OUT'] },
      deleted: null,
    })
    .sort({ 'queuePriority': -1, createdAt: 1 })
    .select('vehicle driver visitType visitStatus queuePriority estimatedWaitMinutes')
    .populate('vehicle', 'registration type')
    .lean()
    .limit(50)
}
```

### Security & Permissions

**Permission Levels:**
```typescript
// graph-api/src/auth/defaultGroupPermissions/yardOperations.ts

export const YARD_OPERATOR_PERMISSIONS = {
  queries: [
    'weighbridgeQueue',
    'loaderQueue',
    'yardVisitHistory',
    'activeYardVisit',
  ],
  mutations: [
    'recordWeight',
    'performInspection',
    'startLoading',
    'completeLoading',
  ],
  subscriptions: [
    'weighbridgeQueueUpdated',
    'loaderQueueUpdated',
    'yardVisitStatusChanged',
  ],
}

export const YARD_MANAGER_PERMISSIONS = {
  ...YARD_OPERATOR_PERMISSIONS,
  mutations: [
    ...YARD_OPERATOR_PERMISSIONS.mutations,
    'overrideItemPrice',
    'adjustLoadedQuantity',
    'resolveOverweight',
    'processRefund',
  ],
}

export const KIOSK_PUBLIC_PERMISSIONS = {
  queries: [
    'lookupYardOrder',
    'availableYardProducts',
    'queuePosition',
  ],
  mutations: [
    'kioskCheckIn',
    'createWalkInOrder',
    'processKioskPayment',
    'captureDriverSignature',
  ],
  subscriptions: [
    'queuePositionUpdated',
  ],
}
```

**Device-Based Access Control:**
```typescript
// graph-api/src/context.ts

export async function validateDeviceAccess(
  deviceId: ObjectId,
  requiredCapabilities: EDeviceCapability[],
  context: CustomContext
): Promise<boolean> {
  const device = await YardDeviceModel.findById(deviceId)
  
  if (!device || device.isActive === false) {
    return false
  }
  
  if (device.site.toString() !== context.site._id.toString()) {
    return false
  }
  
  return requiredCapabilities.every(cap => 
    device.capabilities.includes(cap)
  )
}
```

---

## Summary & Next Steps

### What We've Built

This technical architecture defines a **Unified Yard Operations Platform** consisting of:

1. **Core Domain Model** - Single source of truth (YardVisit) with event-driven timeline
2. **Weighbridge App** - Check-in, inspection, weigh-in/out, charge calculation
3. **Yard/Loader App** - PWA for ground crew with task management and MAKE UP workflow
4. **Kiosk App** - Self-service touchscreen for driver check-in and payment
5. **POS App** - Office interface for walk-in sales and assisted transactions

### Key Architectural Principles

- **Event-Driven:** Every significant action creates an event in the YardVisit timeline
- **Real-Time:** Redis pub/sub with GraphQL subscriptions for multi-device coordination
- **Offline-First:** Service workers and offline queues for uninterrupted operation
- **Multi-Tenant:** Site-based isolation with shared infrastructure
- **Extensible:** Clean integration with existing Allotrac entities (Jobs, Vehicles, Contacts, Items)

### Implementation Roadmap

**Phase 1: Foundation (4-6 weeks)**
- [ ] Create YardVisit, YardOrder, YardCharge, YardPayment entities
- [ ] Implement core GraphQL schema (queries, mutations, types)
- [ ] Set up Redis pub/sub infrastructure
- [ ] Extend IJob, IVehicle, IContact, IItem with yard fields
- [ ] Create YardQueue, YardDevice, YardSiteConfig entities

**Phase 2: Weighbridge App (3-4 weeks)**
- [ ] Build Next.js weighbridge UI (Dashboard, Check-In, Weigh-In/Out)
- [ ] Implement weighbridge GraphQL resolvers
- [ ] Integrate serial port weight capture
- [ ] Add LPR camera integration
- [ ] Build inspection workflow

**Phase 3: Loader App (3-4 weeks)**
- [ ] Build React Native PWA for tablets
- [ ] Implement loader queue and task management
- [ ] Create MAKE UP workflow
- [ ] Add offline queue functionality
- [ ] Test on rugged tablets

**Phase 4: Kiosk & POS (4-5 weeks)**
- [ ] Build touchscreen kiosk interface
- [ ] Integrate Adyen payment terminals
- [ ] Build POS desktop application
- [ ] Implement shift management
- [ ] Add receipt/docket printing

**Phase 5: Testing & Deployment (2-3 weeks)**
- [ ] End-to-end integration testing
- [ ] Performance optimization
- [ ] Load testing with simulated traffic
- [ ] Hardware integration testing (weighbridges, terminals, tablets)
- [ ] Pilot site deployment

### Critical Dependencies

- **Hardware:** Weighbridge scales, LPR cameras, Adyen card terminals, rugged tablets, kiosk touchscreens
- **Services:** Adyen payment gateway, LPR API (PlateRecognizer), Redis for pub/sub
- **Infrastructure:** Deployment to existing Allotrac AWS environment

### Open Questions for Product Team

1. **Payment Processing:** Should we support split payments (part cash, part card)?
2. **Weight Tolerances:** What percentage variance is acceptable between gross/tare?
3. **Contamination Handling:** Automatic rejection vs manual review workflow?
4. **Queue Priority:** Should VIP customers get priority in queues?
5. **Offline Duration:** How long should devices cache data offline (hours? days)?
6. **Receipt Design:** Physical receipt printer or email/SMS only?

---

**Document Version:** 1.0  
**Last Updated:** December 13, 2025  
**Status:** Ready for Technical Review

