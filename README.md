# Bricklink Search Tool

A web-based tool to help Bricklink sellers quickly generate advanced inventory search URLs with custom parameters. This tool simplifies the process of searching and analyzing your Bricklink inventory with powerful filtering options.

## Features

### 🔍 Four Main Tabs

1. **Basic Search** - Simple interface for common searches
   - Search by location/remarks
   - Search by item number
   - Color filtering
   - Reset button to clear all fields

2. **Extended Search** - Advanced filtering with all available options
   - All basic search features
   - Category type filtering
   - Inventory filters (condition, availability, days in inventory, etc.)
   - Quantity and bulk quantity filters
   - Price range filters
   - Set completeness filtering
   - Reset button to clear all fields

3. **Partout Value** - Set analysis tools
   - Calculate partout value of any LEGO set
   - View set inventory/parts list
   - Choose between New/Used condition
   - Option to include/exclude instructions
   - Reset button to clear all fields

4. **Examples Tab** - Comprehensive documentation and usage examples

## How to Use

### Getting Started

1. Open `bricklink_search_tool.html` in any web browser
2. Choose between Basic Search, Extended Search, or Partout Value tabs
3. Fill in your desired search criteria
4. Click "Open in Bricklink" or press Enter to execute the search
5. Use the "Reset All Fields" button to clear all inputs and start fresh

### Primary Search Types (Mutually Exclusive)

Choose **ONE** of these search types:

#### 1. Location/Remarks Search
- **Purpose**: Find items stored in specific locations or with specific remarks
- **Example**: Search for "Bin A5", "Shelf 2", "AA60"
- **Compatible with**: Color filter, all secondary filters
- **Use case**: Organizing physical inventory, finding items by storage location

#### 2. Item Number Search
- **Purpose**: Find all instances of a specific part, set, or minifig in your inventory
- **Example**: Search for part "3001", set "10179", minifig "sw001"
- **Compatible with**: All secondary filters (color filter disabled)
- **Use case**: Checking stock levels of specific items, pricing updates

#### 3. Parts from Set Search
- **Purpose**: View all parts from a specific set that are in your inventory
- **Example**: Search for set "10179" to see which parts you have
- **Compatible with**: Color filter, all secondary filters
- **Use case**: Parting out sets, checking what parts you have from a set

### Secondary Filters (Combine with Any Primary Search)

These filters work with all primary search types:

| Filter | Options | Purpose |
|--------|---------|---------|
| **Category Type** | Parts, Sets, Minifigs, Books, Gear, Catalogs, Instructions, Original Boxes, Unsorted Lots | Filter by item category |
| **Condition** | New, Used, All | Filter by item condition |
| **Availability** | Available, Unavailable, All | Show only items that are/aren't for sale |
| **Inventory Days** | Number of days | Items added in the last X days |
| **Days Since Last Sale** | Number of days | Items not sold in X days (find slow movers) |
| **Set Completeness** | Complete, Incomplete, Sealed, All | For sets only - disabled during location searches |
| **Quantity Min/Max** | Number range | Filter by stock quantity |
| **Bulk Quantity Min/Max** | Number range | Filter by bulk/lot quantity |
| **Price Min/Max** | Dollar amount | Filter by price range |

### Partout Value Tab Features

The Partout Value tab provides two view modes:

1. **Partout Value**: Calculate the break-down value when parting out a set
   - Enter set number (e.g., 75640)
   - Select condition (New/Used)
   - Choose whether to include instructions
   - Opens Bricklink's partout value calculator

2. **Set Inventory**: View the complete parts list for any set
   - Enter set number
   - Opens Bricklink's catalog page showing all parts in the set

## Feature Compatibility Matrix

### Primary Search Type Compatibility

| Feature | Location Search | Item No. Search | Parts from Set |
|---------|----------------|-----------------|----------------|
| Color Filter | ✅ Yes | ❌ No | ✅ Yes |
| Category Type | ✅ Yes | ⚠️ Limited* | ✅ Yes |
| All Other Filters | ✅ Yes | ✅ Yes | ✅ Yes |

*Category Type with Item No. search: Less useful since you're searching for a specific item

### Special Filter Notes

- **Color Filter**: Only available for Location and Parts-from-Set searches (disabled for Item No. search)
- **Set Completeness**: Disabled during Location searches; only relevant when searching for sets
- **Category Type**: Most useful with Location or Parts-from-Set searches
- **Bulk Quantity**: Only relevant for items being sold in bulk/lots
- **Reset Button**: Available on all tabs to quickly clear all fields and start fresh

## Common Use Cases

### Inventory Management

```
Find low stock items:
- Max Quantity: 5
- Availability: Available Only
```

```
Find items in a specific location:
- Search Inventory Location: "Bin A5"
```

```
Find recent additions needing pricing:
- Inventory Days: 7
- Availability: Unavailable Only
```

### Sales Analysis

```
Find slow-moving inventory:
- Days Since Last Sale: 365
- Availability: Available Only
```

```
Find high-value items:
- Min Price: 10.00
- Availability: Available Only
```

### Inventory Organization

```
Find all red parts in storage area:
- Search Inventory Location: "Shelf A"
- Color: Red
- Category Type: Parts
```

```
Check what parts from a set you have:
- Search Parts from Set: "10179"
- Condition: New Only
```

### Quality Control

```
Find incomplete sets:
- Category Type: Sets
- Set Completeness: Incomplete Only
```

```
Find new items not yet listed:
- Condition: New Only
- Availability: Unavailable Only
- Inventory Days: 30
```

### Set Analysis (Partout Value Tab)

```
Calculate partout value for a set:
- View Type: Partout Value
- Set Number: 75640
- Condition: New
- Include Instructions: Yes
```

```
View parts inventory for a set:
- View Type: Set Inventory
- Set Number: 10179
```

## Technical Details

### URL Generation

The tool generates different Bricklink URLs depending on the tab:

**Inventory Search URLs** (Basic/Extended Search):
```
https://www.bricklink.com/v2/inventory_detail.page?[parameters]
```

**Partout Value URLs**:
```
https://www.bricklink.com/catalogPOV.asp?itemType=S&itemNo=[set]&itemQty=1&breakType=M&itemCondition=[N/U]&incInstr=[Y/N]
```

**Set Inventory URLs**:
```
https://www.bricklink.com/v2/catalog/catalogitem.page?S=[set]-1#T=P
```

### Inventory Search Parameters

The tool manages these URL parameters for inventory searches:
- `invSearch`: Search type (R=Remarks, D=Detail)
- `rmkTp`: Remarks type (A=Any word, W=Whole words)
- `catType`: Category type filter
- `invNew`: Condition filter (N=New, U=Used)
- `invAvailable`: Availability (Y=Yes, N=No)
- `q`: Search query text
- `invComplete`: Set completeness (C=Complete, B=Incomplete, S=Sealed) - disabled during location searches
- `setNo`: Set number for parts-from-set search
- `invDays`: Days in inventory
- `invSoldDays`: Days since last sale
- `qMin/qMax`: Quantity range
- `pMin/pMax`: Price range
- `bMin/bMax`: Bulk quantity range
- `colorID`: Color filter ID

### Color Options

The tool includes two color sets:

1. **Common Colors** (default): 24 most frequently used LEGO colors
2. **All Colors**: Complete list of 150+ Bricklink color options

Toggle between them using the "Show all colors" checkbox.

## Browser Compatibility

- ✅ Chrome/Edge (Recommended)
- ✅ Firefox
- ✅ Safari
- ✅ Opera

The tool is built with standard HTML5, CSS3, and vanilla JavaScript - no external dependencies required.

## Installation

1. Download `bricklink_search_tool.html`
2. Open in any web browser
3. Bookmark for quick access (optional)
4. No installation or server required

## Tips & Best Practices

1. **Start Simple**: Use Basic Search for quick queries, switch to Extended for complex analysis
2. **Use Keyboard Shortcuts**: Press Enter in any field to immediately open the search
3. **Reset Button**: Use the gray "Reset All Fields" button to quickly clear all inputs
4. **Combine Filters**: Layer multiple filters for precise inventory analysis
5. **Partout Analysis**: Use the Partout Value tab to evaluate whether to part out sets or sell them complete
6. **Save Common Searches**: Bookmark generated URLs for frequently used searches
7. **Mobile Friendly**: The tool is responsive and works on mobile devices
8. **Privacy**: All processing happens locally in your browser - no data is sent anywhere

## Limitations

- The tool generates search URLs but does not access your Bricklink account directly
- You must be logged into Bricklink for the searches to work
- Some filter combinations may return no results depending on your inventory
- The tool cannot modify your inventory - it only creates search links

## Legal Notice

**BrickLink®** is a trademark of BrickLink Limited, a subsidiary of The LEGO Group.

**LEGO®** is a trademark of The LEGO Group of companies which does not sponsor, authorize or endorse this site.

The BrickLink logo and all BrickLink-related content are the property of BrickLink Limited and The LEGO Group.

This is an independent tool created for personal use and is not affiliated with or endorsed by BrickLink or The LEGO Group.

## Version History

### v3.0 (Current)
- Added Partout Value tab with two view modes:
  - Partout Value calculator for set break-down analysis
  - Set Inventory viewer for parts lists
- Added "Reset All Fields" buttons to all tabs
- Removed Sort By options (simplified interface)
- Fixed: Set Completeness now properly disabled during location searches
- Streamlined partout interface (removed quantity field)

### v2.0
- Added Examples tab with comprehensive documentation
- Improved UI with better hints and tooltips
- Added "Show all colors" toggle for color selection
- Enhanced feature compatibility documentation
- Mobile-responsive design improvements

### v1.0
- Initial release
- Basic and Extended search tabs
- Core filtering functionality
- Color and sort options

## Contributing

This is a personal project, but suggestions and improvements are welcome. Feel free to fork and modify for your own use.

## Support

For issues or questions:
1. Check the Examples tab in the tool for usage guidance
2. Review this README for technical details
3. Refer to Bricklink's official inventory documentation

## License

This tool is provided as-is for personal use. All trademarks belong to their respective owners.

---

**Created for the Bricklink seller community** 🧱
