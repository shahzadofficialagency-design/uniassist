# UniAssist Live Link — Deploy Guide (Roman Urdu)

Ye copy deployment ke liye tayyar ki gayi hai. Original 20 MB ZIP se screenshots
hata kar halki kar di hai, aur 3 fix lagaye hain:

1. `render.yaml` mein `ENVIRONMENT=production` add hai. Is ke baghair public
   site par password-reset token API jawab mein aa sakta tha.
2. Admin ka password ab private hai: Render khud `ADMIN_PASSWORD` bana dega.
   README wala demo password public site par kaam nahi karega, aur demo
   student account bhi public site par nahi banega. Login page se demo
   accounts wali hint bhi hata di hai.
3. `iub-logo.jpg` aur `iub-campus.jpg` ko `frontend/public/assets/` mein rakh
   diya hai, jahan se website unhein dhoondti hai.

Check bhi kar liya hai: 44 tests pass, aur production mode mein private admin
password se login hota hai, demo password se nahi, reset token bhi nahi aata.

## Steps

### 1. GitHub par code daalo
- github.com par new repository banao, naam `uniassist` rakho.
- Is ZIP ko kholo aur `uniassist-deploy` folder ke **andar wali** saari files
  repo ki root mein upload karo. Folder ke andar ek aur folder na bane,
  warna Render ko `render.yaml` nahi milegi. Root mein `render.yaml`,
  `netlify.toml`, `backend`, `frontend`, `data` nazar aane chahiyein.

### 2. Backend live karo (Render)
- render.com par free account banao, **New → Blueprint** select karo.
- Apna GitHub repo connect karo. Render `render.yaml` khud parh lega.
- Deploy ke baad backend ka link milega, maslan
  `https://uniassist-backend.onrender.com`
- Us link ke aage `/docs` laga kar kholo. Khul gaya to backend live hai.
- **Admin password:** Render dashboard → `uniassist-backend` → Environment →
  `ADMIN_PASSWORD` ki value dekho. Admin login yehi password hai
  (email `admin@iub.edu.pk`). Ye kisi ko mat bhejna.

### 3. Frontend live karo (Netlify)
- netlify.com par **Add new site → Import an existing project** se wahi
  GitHub repo select karo.
- Deploy se **pehle** Environment Variables mein ye add karo:
  `VITE_API_BASE_URL = https://uniassist-backend.onrender.com/api`
  (apne asal Render link ke hisaab se badal lena, aakhir mein `/api` zaroor ho)
- Deploy karo aur site ko **public** kar do.
- Netlify jo link dega, maslan `https://uniassist.netlify.app` — yehi tumhara
  asal live link hai, yehi sab ko bhejna hai.

### 4. Aakhri chhota step (security)
- Netlify link milne ke baad Render mein `CORS_ORIGINS` ki value `*` se badal
  kar apna Netlify link kar do, maslan `https://uniassist.netlify.app`
- Render khud dobara deploy kar dega.

## Pehle se samajh lo

- Render free plan so jata hai: pehli dafa link khulne mein 30–60 second lag
  sakte hain. Ye kharabi nahi hai.
- Free plan par database restart par reset ho jata hai: demo users/chats saaf
  ho sakte hain, lekin programs/fees har dafa dobara seed ho jate hain.
  Demo dikhane ke liye theek hai.
- **Kuch photos abhi bhi missing hain.** Original ZIP mein
  `frontend/public/images/` wali photos thi hi nahi (sirf screenshots thay),
  is liye canteen/transport/gallery wali kuch jagah photos nahi dikhengi.
  Agar wo photos tumhare laptop par hain to unhein
  `frontend/public/images/` mein in naamon se daal kar GitHub par dobara
  upload kar do: abbasia-campus.jpg, amphitheater.jpg, faculty-computing.jpg,
  heritage-cafe.jpg, heritage-cafe-2.jpg, iub-campus-life.jpg,
  iub-centenary.jpg, iub-convocation.jpg, iub-labs.jpg, library.jpg,
  main-canteen.jpg, main-canteen-2.jpg, transport-schedule.jpg, aur
  `images/faculties/` mein har faculty ki photo.
  Website in ke baghair bhi chalegi, sirf wo photos wali jagah khaali dikhegi.
