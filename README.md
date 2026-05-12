
Hill Calories AI
Snap a meal. Get instant macros. AI-powered nutrition analysis from any food photo.
 Hill Calories AI 

 License 

 Tech 
🚀 Quick Start
Option 1: Open Directly (No Setup)
bash
Copy
# Just double-click the file
open hill_calories_ai.html

Option 2: Deploy to Production
bash
Copy
# Upload to any static host (Vercel, Netlify, GitHub Pages, Cloudflare Pages)
# Or serve locally:
npx serve .

📸 Features
Table
Feature	Description
📱 Mobile-First	Optimized for phones with touch-friendly controls
📤 Image Upload	Drag & drop, file picker, or camera capture
⚡ Instant Analysis	Simulated AI processing with realistic loading states
🔥 Calorie Ring	Animated circular progress indicator
🥗 Macro Breakdown	Protein, Carbs, Fat with color-coded visual bars
🍽️ Food Detection	Itemized list with confidence scores
📤 Share Results	Web Share API + clipboard fallback
🎨 Glassmorphism UI	Modern dark theme with gradient accents
🛠️ Connect Real AI Backend

The frontend includes a simulated API response. To connect your actual nutrition analysis backend:
Step 1: Replace the simulation function
Find startAnalysis() in the JavaScript and replace the simulateAPIResponse() call with a real fetch:
JavaScript
Copy

async function startAnalysis() {
    if (!currentFile) return;

    document.getElementById('previewContainer').classList.remove('active');
    document.getElementById('analysisLoading').classList.add('active');

    // Create form data
    const formData = new FormData();
    formData.append('image', currentFile);

    try {
        const response = await fetch('https://your-api.com/api/analyze', {
            method: 'POST',
            body: formData,
            // Optional: Add auth headers
            // headers: { 'Authorization': 'Bearer YOUR_TOKEN' }
        });

        if (!response.ok) throw new Error('Analysis failed');

        const data = await response.json();
        displayResults(data);

    } catch (error) {
        showToast('Analysis failed: ' + error.message, 'error');
        resetUpload();
        return;
    }

    document.getElementById('analysisLoading').classList.remove('active');
    document.getElementById('results').classList.add('active');
    showToast('Analysis complete!', 'success');
}

Step 2: Expected API Response Format
Your backend should return JSON matching this structure:
JSON
Copy
{
  "calories": 487,
  "protein": 42,
  "carbs": 35,
  "fat": 18,
  "foodName": "Grilled Chicken Salad",
  "items": [
    {
      "name": "Grilled Chicken Breast",
      "calories": 284,
      "confidence": 98
    },
    {
      "name": "Mixed Greens",
      "calories": 25,
      "confidence": 89
    }
  ]
}

Step 3: Backend Options
Table
Service	Use Case	Cost
OpenAI GPT-4 Vision	General food recognition	~$0.01/image
Google Cloud Vision	Object detection + labels	Free tier: 1000/mo
Clarifai Food Model	Pre-trained food classifier	Free tier available
Custom TensorFlow/PyTorch	Self-hosted model	Infrastructure only
Nutritionix API	Nutrition database lookup	Free tier: 200/day
USDA FoodData Central	Official nutrition data	Free

📁 Project Structure
plain
Copy
hill-calories-ai/
├── hill_calories_ai.html      # Complete single-file app
├── README.md                  # This file
└── assets/                    # (Optional) For future expansion
    ├── images/
    └── icons/
    
🎨 Customization
Change Colors
Edit CSS custom properties in the <style> block:
css
Copy
:root {
    --primary: #10b981;        /* Main accent (emerald) */
    --primary-dark: #059669;   /* Darker shade */
    --primary-light: #d1fae5;  /* Light accent */
    --bg: #0f172a;             /* Background (slate-900) */
    --text: #f8fafc;           /* Text color */
    --text-muted: #94a3b8;     /* Secondary text */
}

Change Demo Foods
Edit the demoFoods array in JavaScript:
JavaScript
Copy
const demoFoods = [
    { name: "Your Food", calories: 300, protein: 20, carbs: 30, fat: 10, confidence: 95 },
    // ... add more
];

🌐 Browser Support
Table
Browser	Support
Chrome / Edge	✅ Full
Safari	✅ Full
Firefox	✅ Full
iOS Safari	✅ Full (camera works)
Android Chrome	✅ Full (camera works)

📱 PWA Ready
To convert to a Progressive Web App (installable on phones):
Add a manifest.json file
Add a service worker for offline support
Add app icons
The page already includes viewport and theme-color meta tags for mobile optimization.

🔒 Security Notes
Image uploads are handled client-side (no server required for the frontend)
No data collection — images are processed in memory and discarded
HTTPS required for camera access on production deployments
CORS headers needed if calling external APIs

📝 License
MIT License — free for personal and commercial use.

🤝 Contributing
Fork the project
Create your feature branch (git checkout -b feature/amazing-feature)
Commit your changes (git commit -m 'Add amazing feature')
Push to the branch (git push origin feature/amazing-feature)
Open a Pull Request
