# Backend Routes
## HTML
- `GET /` `StaticPagesController#root`
## API Endpoints
### **`users`**
- `GET` `/api/users` - returns the user information containing assets/watchlists/buying power **?**
- `POST` `/api/users` - sign up
### **`session`**
- `POST /api/session` - log in
- `DELETE /api/session` - log out
### **`stocks`**
- `GET /api/stocks` - returns list of stocks **?**
- `GET /api/stocks/:id` - returns stock/asset
### **`cryptocurrency`**
- `GET /api/cryptocurrency` - returns list of cryptocurrency **?**
- `GET /api/cryptocurrency/:id` - returns specific cryptocurrency
### **`assets`**
- `GET /api/assets` - returns list of assets
- `GET /api/assets/:id` - returns specific asset **?**
- `POST /api/assets` - purchasing a stock/crypto/asset will add that specific asset to asset list
- `DELETE /api/assets/:id` - selling a stock/crypto/asset will remove that specific asset from asset list
### **`watchlist stocks`**
- `GET /api/watchlists` - returns list of watchlist stocks
- `GET /api/watchlist_item/:id` - returns specific watchlist stock **?**
- `POST /api/watchlist/:id` - adds a stock to watchlist
- `PATCH /api/watchlist/:id` - buying/selling a stock/crypto/asset will add/remove that specific asset from watchlist
- `DELETE /api/watchlist/:id` - removes a stock from watchlist
### **`watchlist crypto`**
- `GET /api/watchlists` - returns list of watchlist crypto
- `GET /api/watchlist_item/:id` - returns specific watchlist crypto**?**
- `POST /api/watchlist/:id` - adds a cryptoto watchlist
- `PATCH /api/watchlist/:id` - buying/selling a stock/crypto/asset will add/remove that specific asset from watchlist
- `DELETE /api/watchlist/:id` - removes a crypto from watchlist