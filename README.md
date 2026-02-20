# Team Timezones 🌍

A beautiful, interactive web application to visualize team member timezones with a dynamic time slider. Perfect for distributed teams to plan meetings and understand when colleagues are available across different time zones.

![Team Timezones Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-blue?style=for-the-badge&logo=github)

## ✨ Features

- **🎯 Interactive Time Slider**: Drag to see what time it will be for everyone at any hour
- **📍 Automatic Timezone Detection**: Uses your local timezone as the reference point
- **🔤 Alphabetical Sorting**: Team members displayed in easy-to-scan alphabetical order
- **🏳️ Visual Indicators**: Country flags and color coding for different regions
- **📱 Responsive Design**: Works seamlessly on desktop and mobile devices
- **⚡ Real-time Updates**: No API calls needed - all calculations done locally
- **🎨 Modern UI**: Clean, dark theme with smooth animations
- **📋 Team Dropdown**: Easy switching between multiple teams
- **📍 Location Display**: Shows actual cities/locations (e.g., "Pune, India" instead of "Asia/Kolkata")
- **📝 Built-in Instructions**: Collapsible guide for adding new teams
- **🔄 Auto-discovery**: Automatically finds and loads available team configurations

## 🚀 Quick Start

### Option 1: GitHub Pages (Recommended)
Visit the live demo: **[Team Timezones](https://chitamoor.github.io/team-timezones/)**

### Option 2: Local Development
```bash
# Clone the repository
git clone https://github.com/chitamoor/team-timezones.git
cd team-timezones

# Start a local server
python3 -m http.server 8000
# or
npx serve .

# Open in browser
open http://localhost:8000
```

## 📁 Team Configuration

### JSON Format
Create team files in the `teams/` directory using this format:

```json
{
  "teamName": "Your Team Name",
  "members": [
    {
      "name": "Alice Johnson",
      "timezone": "America/Los_Angeles",
      "location": "San Francisco, CA, USA"
    },
    {
      "name": "Bob Smith", 
      "timezone": "Europe/London",
      "location": "London, UK"
    },
    {
      "name": "Charlie Chen",
      "timezone": "Asia/Kolkata",
      "location": "Pune, India"
    }
  ]
}
```

### Field Descriptions
- **`teamName`**: Display name shown in the dropdown selector
- **`members`**: Array of team member objects
- **`name`**: Team member's full name
- **`timezone`**: Required - IANA timezone identifier for calculations
- **`location`**: Optional - Actual city/location for display

### Supported Timezones
Common timezone identifiers:
- **US West Coast**: `America/Los_Angeles`
- **US East Coast**: `America/New_York`
- **US Mountain**: `America/Denver`
- **Canada**: `America/Toronto`
- **UK**: `Europe/London`
- **Germany**: `Europe/Berlin`
- **India**: `Asia/Kolkata`
- **Japan**: `Asia/Tokyo`
- **Australia**: `Australia/Sydney`

[Full timezone list](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)

## 🌍 Timezone Support

### Universal Timezone Compatibility
The application **automatically supports ANY valid IANA timezone** without code changes:
- ✅ **All 400+ IANA timezones** work immediately
- ✅ **Automatic DST handling** via browser APIs
- ✅ **Accurate calculations** using native JavaScript
- ✅ **No external dependencies** or API calls needed

### Visual Customization
The app includes custom flags and colors for common timezones:

#### Americas 🌎
- 🇺🇸 `America/Los_Angeles` (US West Coast)
- 🇺🇸 `America/Denver` (US Mountain)
- 🇺🇸 `America/Chicago` (US Central)
- 🇺🇸 `America/New_York` (US East Coast)
- 🇺🇸 `America/Phoenix` (Arizona)
- 🇲🇽 `America/Mexico_City` (Mexico)
- 🇧🇷 `America/Sao_Paulo` (Brazil)
- 🇧🇴 `America/La_Paz` (Bolivia)

#### Canada 🇨🇦
- 🇨🇦 `America/Vancouver` (British Columbia)
- 🇨🇦 `America/Edmonton` (Alberta)
- 🇨🇦 `America/Winnipeg` (Manitoba)
- 🇨🇦 `America/Toronto` (Ontario)
- 🇨🇦 `America/Montreal` (Quebec)
- 🇨🇦 `America/Halifax` (Nova Scotia)
- 🇨🇦 `America/St_Johns` (Newfoundland)

#### Latin America 🌎
- 🇨🇴 `America/Bogota` (Colombia)
- 🇨🇷 `America/Costa_Rica` (Costa Rica)
- 🇬🇹 `America/Guatemala` (Guatemala)
- 🇭🇳 `America/Tegucigalpa` (Honduras)
- 🇳🇮 `America/Managua` (Nicaragua)
- 🇵🇦 `America/Panama` (Panama)
- 🇻🇪 `America/Caracas` (Venezuela)
- 🇵🇪 `America/Lima` (Peru)
- 🇪🇨 `America/Quito` (Ecuador)
- 🇨🇱 `America/Santiago` (Chile)
- 🇦🇷 `America/Buenos_Aires` (Argentina)
- 🇺🇾 `America/Montevideo` (Uruguay)
- 🇵🇾 `America/Asuncion` (Paraguay)
- 🇧🇷 `America/Rio_Branco` (Brazil West)
- 🇧🇷 `America/Manaus` (Brazil Central)
- 🇧🇷 `America/Fortaleza` (Brazil Northeast)
- 🇧🇷 `America/Recife` (Brazil East)
- 🇧🇿 `America/Belize` (Belize)
- 🇸🇻 `America/El_Salvador` (El Salvador)

#### Europe 🌍
- 🇬🇧 `Europe/London` (UK)
- 🇩🇪 `Europe/Berlin` (Germany)
- 🇫🇷 `Europe/Paris` (France)
- 🇳🇱 `Europe/Amsterdam` (Netherlands)
- 🇪🇸 `Europe/Madrid` (Spain)
- 🇮🇹 `Europe/Rome` (Italy)
- 🇸🇪 `Europe/Stockholm` (Sweden)
- 🇺🇦 `Europe/Kiev` / `Europe/Kyiv` (Ukraine)

#### Asia-Pacific 🌏
- 🇮🇳 `Asia/Kolkata` (India)
- 🇯🇵 `Asia/Tokyo` (Japan)
- 🇨🇳 `Asia/Shanghai` (China)
- 🇸🇬 `Asia/Singapore` (Singapore)
- 🇰🇷 `Asia/Seoul` (South Korea)
- 🇹🇭 `Asia/Bangkok` (Thailand)
- 🇦🇪 `Asia/Dubai` (UAE)
- 🇦🇺 `Australia/Sydney` (Australia East)
- 🇦🇺 `Australia/Melbourne` (Australia Southeast)
- 🇳🇿 `Pacific/Auckland` (New Zealand)

#### Africa 🌍
- 🇪🇬 `Africa/Cairo` (Egypt)
- 🇿🇦 `Africa/Johannesburg` (South Africa)

### Adding New Timezones
**For team members**: Simply use any valid IANA timezone in your configuration:
```json
{
  "name": "Your Name",
  "timezone": "Pacific/Honolulu",  // Any valid timezone works!
  "location": "Honolulu, Hawaii"
}
```

**Unknown timezones get**:
- 🌍 Globe flag (universal indicator)
- Gray color scheme
- **Full functionality** (time calculations work perfectly)

**For developers**: To add custom flags/colors for new timezones, extend the `timezoneFlags` object in `index.html`.

[Complete IANA timezone list](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)

## 🔧 Adding Your Team

### Method 1: GitHub (Recommended)
1. Fork the [repository](https://github.com/chitamoor/team-timezones)
2. Create `teams/team-yourname.json` with your team data
3. Submit a pull request

### Method 2: Local Development
1. Create a new JSON file: `teams/team-yourname.json`
2. Add your team configuration using the format above
3. The app will automatically discover your team file
4. Refresh the page to see your team in the dropdown

### Method 3: Direct Contribution
Send your team JSON file to the repository maintainer

## 🎨 Features in Detail

### Interactive Time Slider
- **Current Time**: Defaults to your local time
- **15-minute increments**: Precise scheduling assistance
- **Real-time updates**: All team member times update instantly
- **Date awareness**: Shows next/previous day when crossing midnight

### Visual Design
- **Country Flags**: Automatic flag detection based on timezone
- **Color Coding**: Different colors for different regions
- **Responsive Layout**: Works on desktop, tablet, and mobile
- **Dark Theme**: Easy on the eyes for extended use

### Team Management
- **Multiple Teams**: Support for unlimited team configurations
- **Auto-discovery**: No manual configuration needed
- **Backward Compatibility**: Supports legacy JSON formats
- **Error Handling**: Graceful fallbacks for missing data

## 🛠️ Technical Details

### Architecture
- **Pure HTML/CSS/JavaScript**: No build process required
- **Client-side only**: No server dependencies
- **Modern ES6+**: Uses latest JavaScript features
- **Progressive Enhancement**: Works without JavaScript (basic functionality)

### Browser Support
- Chrome/Edge 80+
- Firefox 75+
- Safari 13+
- Mobile browsers (iOS Safari, Chrome Mobile)

### Performance
- **Lightweight**: < 50KB total size
- **Fast loading**: No external dependencies
- **Efficient calculations**: Optimized timezone math
- **Minimal requests**: Only loads team data as needed

## 📝 Contributing

### Adding Features
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

### Reporting Issues
- Use GitHub Issues for bug reports
- Include browser version and steps to reproduce
- Screenshots are helpful for UI issues

### Team Data Updates
- Team members can update their own information
- Submit PRs for team configuration changes
- Ensure timezone accuracy for your location

## 🔒 Privacy & Security

- **No data collection**: All processing happens locally
- **No external APIs**: Timezone calculations are client-side
- **No tracking**: No analytics or user monitoring
- **Open source**: Full transparency of code and functionality

## 📄 License

MIT License - feel free to use this for your own teams and organizations.

## 🙏 Acknowledgments

- Built for distributed teams who need better timezone coordination
- Inspired by the challenges of global remote work
- Thanks to all contributors and team members who provided feedback

---

**Live Demo**: https://chitamoor.github.io/team-timezones/

**Repository**: https://github.com/chitamoor/team-timezones