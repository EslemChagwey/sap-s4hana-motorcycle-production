# Motorcycle Production and Maintenance in SAP S/4HANA

End-to-end lab project covering purchasing (MM), production (PP) and maintenance (EAM) for a motorcycle assembly line.

ERP module, ESPRIT, 2026/2027. All data comes from a SAP training system and the fictional company Global Bike.

**[Read the full project report (PDF)](docs/project-report.pdf)**

## Results

- Components purchased and received for 100 motorcycles
- 100 finished motorcycles in stock, facing a customer order for 100
- 7 work centers, all below the 2-minute takt time, with a planned line balance of 81%
- One breakdown handled from the notification to the closed work order

## Process

```mermaid
flowchart LR
    A[Master data] --> B[Purchase orders]
    B --> C[Goods receipt]
    C --> D[Production]
    D --> E[100 motorcycles in stock]
    F[Breakdown notification] --> G[Work order]
    G --> H[Confirmation]
    H --> I[Order closed]
```

## Product structure

```mermaid
flowchart TD
    M[Motorcycle] --> C[Frame x1]
    M --> E[Clutch x1]
    M --> T[Dashboard x1]
    C --> R[Wheel x2]
    E --> G[Handlebar x1]
```

## Purchasing (MM)

![Purchase orders](docs/images/mm-purchase-orders.png)

## Production (PP)

![Bill of materials](docs/images/pp-bom-motorcycle.png)

![Stock and requirements list](docs/images/pp-stock-requirements.png)

## Maintenance (EAM)

![Closed work order](docs/images/eam-order-closed.png)

## Transactions covered

| Module | Transactions |
|---|---|
| MM | `BP`, `ME11`, `ME21N`, `MIGO` |
| PP | `MM01`, `CS01`, `CR01`, `CA01`, `C223`, `MD61`, `MD02`, `MD04`, `CO15` |
| EAM | `IL01`, `IE01`, `IW21`, `IW22`, `IW32`, `IW41`, `IK01`, `IK11` |

## Known limits

- Supplier invoices were not yet posted
- The automatic maintenance plan could not be created because the training system had no number range for it
- The product structure is simplified for training

## Repository structure

```
docs/project-report.pdf   Full report
docs/images/              SAP screenshots
data/                     Materials, bill of materials, work centers and purchase orders (CSV)
```

## Contact

Chagwey Eslem, electromechanical engineering student at ESPRIT, Tunisia

[github.com/EslemChagwey](https://github.com/EslemChagwey)

*Student project, not affiliated with or endorsed by SAP.*
