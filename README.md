# Bracket Brawl Live

Real-time browser tournament game for player, host/admin, and big-screen views.

## Run locally

Open `dist/index.html` directly, or serve the `dist` folder with any static web server:

```powershell
python -m http.server 8000 --directory dist
```

Then open `http://localhost:8000/index.html`.

## Views

- Player: `?view=play&room=room-07`
- Host/admin: `?view=host&room=room-07`
- Big screen: `?view=display&room=room-07`

## Host login

The host signs in with Firebase Authentication. In the Firebase console, turn on the Email/Password provider
and add one user for the host. No password is stored in this repository.

## Deployment

The project is a static site. Deploy the `dist` folder with Firebase Hosting, Vercel, Netlify, or another static host. Configure the custom domain in the hosting provider after deployment.

## Important production checklist

- Use Firebase Blaze for events with more than 100 simultaneous connections.
- Set Realtime Database rules so only the host account can change or delete rooms. The login screen alone does not protect the data.
- Never commit production passwords or private service-account keys.
- Reset the event room before each tournament and verify the host and display links on real phones.
