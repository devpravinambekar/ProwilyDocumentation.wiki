# Manufacturing Execution System (MES)

A Manufacturing Execution System (MES) is a software system used to monitor, control, and optimize manufacturing processes on the shop floor in real time. It acts as a bridge between enterprise-level systems and physical production systems.

MES connects:

- Enterprise Resource Planning (ERP) systems for planning and business operations  
- Shop floor systems such as machines, PLCs, and IoT devices  

The primary role of MES is to ensure that manufacturing operations are executed efficiently, accurately, and with full traceability.

---

## 2. Position in Enterprise Architecture

MES sits between ERP and shop floor systems.

### Flow


- ERP defines what to produce (work orders, demand, inventory)  
- MES manages how production is executed  
- Machines perform the actual production  
- MES continuously collects and processes real-time data  

<img width="1049" height="566" alt="mermaid-diagram (1)" src="https://github.com/user-attachments/assets/e8c9435c-23ee-43d2-bdb1-76171ff6fd8e" />

---

## 3. Core Functional Areas

### 3.1 Production Management

- Creation and execution of work orders  
- Routing definition (sequence of operations)  
- Dispatching jobs to work centers  

This component acts as a workflow orchestration layer.

---

### 3.2 Resource Management

- Machine allocation  
- Operator assignment  
- Tool and equipment tracking  

Ensures optimal utilization of manufacturing resources.

---

### 3.3 Quality Management

- Inspection processes  
- Defect tracking  
- Statistical Process Control (SPC)  

Supports compliance and quality assurance.

---

### 3.4 Inventory and Material Tracking

- Raw material tracking  
- Work-in-progress (WIP) tracking  
- Finished goods tracking  
- Lot and batch management  

Provides full traceability across the production lifecycle.

---

### 3.5 Data Collection and Integration

- Integration with PLCs and SCADA systems  
- IoT-based sensor data ingestion  
- Real-time machine status monitoring  

Enables continuous visibility into shop floor activities.

---

### 3.6 Performance and Analytics

- Overall Equipment Effectiveness (OEE)  
- Downtime analysis  
- Production efficiency metrics  

Supports operational decision-making.

---

## 4. Key Concepts

### 4.1 Work Order

A formal instruction to produce a specific quantity of a product within a defined timeframe.

---

### 4.2 Routing

The sequence of operations required to manufacture a product.

**Example:**
Cutting → Assembly → Painting → Packaging


---

### 4.3 Work Center / Work Station

A physical or logical location where a specific operation is performed.

---

### 4.4 Work in Progress (WIP)

Items that are currently undergoing production but are not yet completed.

---

### 4.5 Genealogy and Traceability

The ability to track:

- Raw materials used in production  
- Machines involved  
- Operators and process steps  

Critical for industries such as pharmaceuticals, automotive, and food processing.

---

### 4.6 Real-Time Events

MES systems operate on continuous event streams such as:

- Machine started or stopped  
- Job completed  
- Quality inspection passed or failed  

---

## 5. MES vs ERP

| Aspect   | MES                        | ERP                         |
|----------|----------------------------|-----------------------------|
| Focus    | Execution                  | Planning                    |
| Data     | Real-time, high-frequency  | Aggregated, transactional   |
| Latency  | Seconds or milliseconds    | Minutes or hours            |
| Users    | Shop floor operators       | Business users              |