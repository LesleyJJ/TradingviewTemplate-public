# TradingView Template for MetaTrader 5

A simple MetaTrader 5 script that applies a default chart template to your trading charts, providing a consistent visual setup for technical analysis.

![SMC Indicator Screenshot 2](image_2.png)

![SMC Indicator Screenshot 1](image_1.png)

## Overview

This repository contains a MetaTrader 5 script and template files that allow you to quickly apply a standardized chart configuration to your trading charts. The template includes optimized color schemes and display settings for better chart analysis.

## Files Included

- `ApplyDefaultTemplate.mq5` - The main script file that applies the template
- `ApplyDefaultTemplate.mqproj` - MetaTrader 5 project configuration file
- `DefaultTemplate.tpl` - The chart template file with predefined settings
- `.gitignore` - Git ignore file for MetaTrader 5 specific files

## Features

- **One-Click Template Application**: Quickly apply consistent chart settings
- **Optimized Color Scheme**: Professional color configuration for better visibility
- **Error Handling**: Includes error checking and logging for troubleshooting
- **Easy Integration**: Simple script that can be run on any chart

## Installation

1. **Download the files** to your MetaTrader 5 installation directory:
   ```
   MetaTrader 5/MQL5/Scripts/TradingviewTemplate/
   ```

2. **Copy the template file** to your templates directory:
   ```
   MetaTrader 5/templates/DefaultTemplate.tpl
   ```

3. **Compile the script** in MetaEditor or restart MetaTrader 5 to auto-compile

## Usage

### Method 1: Script Execution
1. Open MetaTrader 5
2. Navigate to the Navigator panel
3. Go to Scripts → TradingviewTemplate
4. Double-click on `ApplyDefaultTemplate`
5. The template will be applied to the current chart

### Method 2: Manual Template Application
1. Right-click on any chart
2. Select "Template" → "Load Template"
3. Choose `DefaultTemplate.tpl`
4. Click "Open"

## Template Configuration

The default template includes:
- **Chart Colors**: Professional dark theme with optimized contrast
- **Grid Settings**: Subtle grid lines for better price level identification
- **Volume Display**: Configured for optimal volume analysis
- **Scale Settings**: Fixed scale for consistent price range viewing
- **Window Configuration**: Optimized window size and positioning

## Customization

To modify the template:
1. Apply the template to a chart
2. Make your desired changes (colors, indicators, etc.)
3. Right-click on the chart
4. Select "Template" → "Save Template"
5. Save as `DefaultTemplate.tpl` to overwrite the existing template

## Troubleshooting

### Common Issues

**Template not found error:**
- Ensure `DefaultTemplate.tpl` is in the correct templates directory
- Check file permissions and ensure the file is not corrupted

**Script compilation errors:**
- Verify you're using MetaTrader 5 (not MT4)
- Check that all files are in the correct directories
- Restart MetaTrader 5 after copying files

**Template not applying:**
- Check the MetaTrader 5 journal for error messages
- Ensure the chart is not locked or in a read-only state
- Try applying the template manually first

## Requirements

- MetaTrader 5 platform
- MQL5 programming environment (included with MT5)

## License

Copyright © 2025 LesleyJJ. All rights reserved.

## Contributing

Feel free to submit issues, feature requests, or pull requests to improve this template.

## Support

For issues or questions:
1. Check the troubleshooting section above
2. Review MetaTrader 5 documentation
3. Consult your broker's support resources

---

**Note**: Always test scripts on a demo account before using them with real money. Trading involves risk, and past performance does not guarantee future results.

The full source code is not publicly available. If you are interested in accessing the source code or collaborating, please [contact me](mailto:jacobjohnlesley@gmail.com).
