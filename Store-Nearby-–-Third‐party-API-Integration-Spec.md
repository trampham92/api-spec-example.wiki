# Store Nearby – Third-party API Integration Spec

## 1. Overview
This API retrieves nearby store information based on the user's current location.  
It internally calls a **third-party location API** (e.g., Google Places) to fetch data, then processes and maps it into our system’s format.

**Flow:**  
Client → Our API → Third-party API → Our API (mapping & response) → Client

---

## 2. Our API Specification

| Item | Description |
|------|--------------|
| **Endpoint** | `/api/store/nearby` |
| **Method** | `GET` |
| **Authentication** | Required (Bearer Token) |
| **Description** | Get nearby stores within a given distance, with optional filters (category, rating, open status). |

### Request Parameters

| Name | Type | Required | Description |
|------|------|-----------|-------------|
| `lat` | `number` | ✅ | User latitude |
| `lng` | `number` | ✅ | User longitude |
| `radius` | `number` | ❌ | Search radius (default = 1000m) |
| `category` | `string` | ❌ | Filter stores by category |
| `is_open` | `boolean` | ❌ | Filter only stores that are currently open |
| `min_rating` | `number` | ❌ | Filter stores above this rating |

---

## 3. Outbound Request (to Third-party API)

| Item | Description |
|------|--------------|
| **Endpoint** | `https://api.thirdparty.com/v1/places/nearbysearch` |
| **Method** | `GET` |
| **Auth Type** | API Key |
| **Note** | System appends `api_key` automatically when calling this API. |

### Request Example

```bash
GET https://api.thirdparty.com/v1/places/nearbysearch
  ?lat=35.6895
  &lng=139.6917
  &radius=1000
  &category=restaurant
  &key=xxxxxx
```

### Example Outbound Response
```json
{
  "results": [
    {
      "place_id": "1",
      "name": "Tokyo Sushi",
      "vicinity": "1-2-3 Shibuya, Tokyo",
      "rating": 4.3,
      "opening_hours": { "open_now": true },
      "geometry": { "location": { "lat": 10.774, "lng": 106.662 } },
      "types": ["cafe", "store", "restaurant"]
    }
  ],
  "status": "OK"
}
```

### 4. Mapping Table

| Our Field | Third-party Field | Type | Notes |
|------------|-------------------|-------|-------|
| `store_id` | `place_id` | string | Unique ID of the store |
| `store_name` | `name` | string | Store display name |
| `address` | `vicinity` | string | Address text |
| `latitude` | `geometry.location.lat` | number | Latitude |
| `longitude` | `geometry.location.lng` | number | Longitude |
| `rating` | `rating` | number | Average rating |
| `is_open` | `opening_hours.open_now` | boolean | Might be missing for some stores |
| `category` | `types[]` | string | types |

### 5. Example Response (Our System)

```json
{
  "status": "success",
  "data": [
    {
      "store_id": "1",
      "store_name": "Tokyo Sushi",
      "address": "1-2-3 Shibuya, Tokyo",
      "latitude": 35.658,
      "longitude": 139.701,
      "rating": 4.3,
      "is_open": true,
      "category": "restaurant"
    }
  ]
}
```
### 6. Filter Behavior

The API supports optional filters that modify either the **outbound request** sent to the third-party API, or the **data filtering** performed after receiving the response.

| Filter | Behavior | Outbound Parameter | Processed Where |
|---------|-----------|--------------------|------------------|
| `category` | Only show stores under this category | `type={category}` | Sent to third-party API |
| `is_open` | Only return stores that are currently open | Filtered after response | Handled by our API |
| `min_rating` | Only show stores with `rating >= min_rating` | Filtered after response | Handled by our API |
| `radius` | Restrict distance for nearby search | `radius={radius}` | Sent to third-party API |

**Notes:**
- Filters like `category` and `radius` affect the request **before** it’s sent out (outbound).
- Filters like `is_open` and `min_rating` are applied **after** receiving data from the third-party API (inbound post-processing).

---

### 7. Error Handling

Our system handles errors both from the **third-party API** and from **internal processing** during mapping or data transformation.

| Case | Description | Our Response | Notes |
|------|--------------|--------------|-------|
| Third-party API timeout | No response within 5 seconds | `504 Gateway Timeout` | Retry mechanism triggered if configured |
| Invalid API Key | Auth error from third-party | `502 Bad Gateway` | Logged with error code from partner |
| Third-party API returns empty | No stores found | `200 OK`, `"data": []` | Treated as valid response |
| Mapping error | Unexpected or missing field type | Default values substituted | Logged internally for debugging |
| Third-party API structure changed | Contract mismatch | `502 Bad Gateway` | Indicates need for mapping update |

**Notes:**
- All outbound/inbound errors are logged for traceability.  
- For timeout or connection issues, BE can simulate or mock these cases in staging for QC testing.

