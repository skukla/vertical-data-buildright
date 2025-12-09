# BuildRight Vertical Data Pack

Sample data pack for the BuildRight building materials demo.

## Installation

### Via GitHub Remote (Recommended)

In Adobe Commerce Admin:
1. Go to **System → Data Transfer → Import Data Pack**
2. Enter the GitHub URL: `https://github.com/OWNER/vertical-data-buildright/archive/refs/heads/main.zip`
3. Click **Import**

### Via CLI

```bash
bin/magento gxd:datainstall https://github.com/OWNER/vertical-data-buildright/archive/refs/heads/main.zip --remote=1
```

Or if installed locally:

```bash
bin/magento gxd:datainstall /path/to/vertical-data-buildright
```

## Contents

### Data Files (`data/accs/`)

| File | Description |
|------|-------------|
| `accs_stores.json` | Website, store, and store view configuration |
| `accs_customer_groups.json` | Customer groups for B2B pricing tiers |
| `accs_attribute_sets.json` | Product attribute sets |
| `accs_product_attributes.json` | Custom product attributes |
| `accs_attribute_assign_to_set.json` | Attribute to set assignments |
| `accs_categories.json` | Category tree structure |
| `accs_products.json` | 146 building material products |
| `accs_product_images_1.json` | Product images (base64 encoded) |
| `accs_customers.json` | Demo customer accounts |

### Media Files (`media/`)

Product images in Magento structure: `media/catalog/product/{x}/{y}/FILENAME.png`

## Store Configuration

- **Website**: `buildright` / BuildRight Website
- **Store**: `buildright_store` / BuildRight Store
- **Store View**: `buildright_us` / BuildRight US
- **Root Category**: BuildRight

## Customer Groups

| Group | Discount |
|-------|----------|
| US-Retail | 0% |
| Retail-Registered | 5% |
| Trade-Professional | 15% |
| Production-Builder | 20% |
| Wholesale-Reseller | 25% |

## Notes

- Pricing (tier prices) is handled via Adobe Commerce Optimizer (ACO), not this data pack
- This data pack creates the catalog structure; ACO manages personalized pricing

