# 📊 PMO Dashboard - Argentina Training Tracker

**Real-time Training Dashboard for Multi-Currency Balance Training**

## 🎯 How to Use

### For PMO (You - The Editor):
1. **Open** the dashboard at: https://your-username.github.io/pmo-dashboard/
2. **Edit** sessions, mark tasks as completed
3. **Changes save automatically** to your browser
4. **To publish changes:**
   - Click "💾 Download" button
   - Upload the JSON file to this repo (replace `data.json`)
   - **OR** Edit `data.json` directly in GitHub

### For Team Members (Viewers):
1. **Open** the dashboard link
2. **Click** "🔄 Refresh Now" to see latest changes
3. **Dashboard auto-refreshes** every 30 seconds
4. **View** progress, tasks, and KPIs

## 📋 Features

- ✅ Real-time KPIs (Sessions, Progress, Overdue tasks)
- ✅ Task management with filters (Status, Person, Urgency, Search)
- ✅ Session tracking with trainer assignments
- ✅ Auto-save to browser
- ✅ Export/Import data
- ✅ Auto-refresh every 30 seconds

## 🚀 Quick Setup

1. **Fork** this repository
2. **Replace** `data.json` with your initial data
3. **Enable** GitHub Pages: Settings → Pages → Source: main branch
4. **Share** the link: `https://your-username.github.io/pmo-dashboard/`

## 📊 Data Structure

The dashboard uses `data.json` with this structure:
```json
{
  "sessions": [...],
  "people": [...],
  "steps": [...],
  "holidays": [...],
  "activity": [...]
}
```

## 🔧 Updating Data

**Option 1: Via GitHub (Recommended)**
1. Make changes in dashboard
2. Download JSON
3. Upload to repo (replace `data.json`)
4. Commit changes
5. Team sees updates in 30 seconds

**Option 2: Direct GitHub Edit**
1. Go to repo → Click `data.json`
2. Click ✏️ Edit
3. Make changes
4. Commit changes
5. Team sees updates

## 👥 Team Access

Share this link with your team:
```
https://your-username.github.io/pmo-dashboard/
```

No login required - anyone with the link can view!

---

**Last Updated:** Auto-updated with each commit
**Owner:** PMO Argentina