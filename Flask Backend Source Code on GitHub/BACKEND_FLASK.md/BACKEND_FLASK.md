# Flask Backend Reference — CityPulse Transit (`app.py`)

Complete reference for the stateless Python/Flask backend located at [app.py](file:///home/antigravity/app.py), designed to run behind Gunicorn/Nginx on AWS EC2 with IAM Role `CityBusEC2Role` (least-privilege DynamoDB + SNS access) and an ALB health check at `/health`.

---

## 1. Architecture & Code Layout

| Section | Lines | Purpose |
| --- | --- | --- |
| Configuration & Flask setup | `L58–L90` | Reads env vars (`AWS_REGION`, table names, `SNS_TOPIC_NAME`, `SIMULATOR_API_KEY`, `ENABLE_DEMO_FALLBACK`) and configures secure session cookies (`HttpOnly`, `SameSite=Lax`, `Secure` in production). |
| Serialization & helpers | `L96–L190` | `to_decimal` / `from_decimal` for DynamoDB float handling, UTC timestamp formatting, status badge CSS mapping, and admin stop-list parsing. |
| Local preview store | `L196–L238` | In-memory `DEMO_STORE` (active only when AWS credentials/tables are not configured and `ENABLE_DEMO_FALLBACK=true`) + `ALERT_DEDUP_CACHE`. |
| AWS wrapper (`AwsBackend`) | `L244–L313` | Lazy Boto3 DynamoDB/SNS initialization via default credential chain (`CityBusEC2Role` on EC2), tracks health, and discovers the `CityBusRouteAlerts` topic ARN. |
| Data access layer | `L319–L688` | Wrapped CRUD for `BusRoutes`, `LiveBuses` (`route_id-index` GSI `Query`), `BusAlerts`, `BusUsers`, and SNS `publish`/`subscribe` with `try/except AWS_ERRORS`. |
| Alert & movement engine | `L691–L802` | `evaluate_automated_alerts` triggers deduplicated delay and "2 stops away" proximity alerts; `advance_bus_one_stop` steps buses along stops and reverses at terminals. |
| Auth decorators & globals | `L808–L852` | `@login_required`, `@admin_required`, `hmac.compare_digest` check for `X-Simulator-Key`, and Jinja2 template globals. |

---

## 2. All Flask Routes

| Route | Method(s) | Auth | Handler | Purpose |
| --- | --- | --- | --- | --- |
| `/health` | `GET` | Public | `health` (`L858–L874`) | ALB health check (`200` JSON with AWS connection status & mode). |
| `/` | `GET` | Public | `index` (`L880–L925`) | Commuter home with route search (`route_number`, `source_stop`, `destination_stop`). |
| `/routes/<route_id>` | `GET` | Public | `route_tracker` (`L928–L947`) | Live stop timeline, active buses, and route alerts. |
| `/alerts` | `GET`, `POST` | Public | `alerts` (`L950–L1036`) | Subscribe/unsubscribe Email or SMS (E.164) to SNS + alert log. |
| `/login` | `GET`, `POST` | Public | `login` (`L1042–L1069`) | Verifies hashed password via `check_password_hash` and sets signed session. |
| `/register` | `GET`, `POST` | Public | `register` (`L1072–L1127`) | Validates inputs and creates a commuter account in `BusUsers`. |
| `/logout` | `POST` | Public | `logout` (`L1130–L1134`) | Clears session. |
| `/admin` | `GET` | Admin | `admin` (`L1140–L1155`) | Operator dashboard for routes, fleet, and alerts. |
| `/admin/routes` | `POST` | Admin | `admin_save_route` (`L1158–L1196`) | Add or edit a bus route in `BusRoutes`. |
| `/admin/routes/<route_id>/delete` | `POST` | Admin | `admin_delete_route` (`L1199–L1204`) | Delete a bus route. |
| `/admin/buses/update` | `POST` | Admin | `admin_update_bus` (`L1207–L1279`) | Update bus status/ETA/occupancy/stop (optional auto delay alert). |
| `/admin/buses/tick` | `POST` | Admin | `admin_tick_fleet` (`L1282–L1301`) | Advance all buses one stop for quick testing. |
| `/admin/alerts/broadcast` | `POST` | Admin | `admin_broadcast_alert` (`L1304–L1333`) | Publish manual alert to `CityBusRouteAlerts` via SNS. |
| `/api/routes` | `GET` | Public | `api_routes` (`L1339–L1346`) | JSON route search endpoint. |
| `/api/routes/<route_id>/buses` | `GET` | Public | `api_route_buses` (`L1349–L1364`) | JSON live bus positions polled every 10s by `route_tracker.html`. |
| `/api/buses/<bus_id>/location` | `POST` | Admin or `X-Simulator-Key` | `api_update_bus_location` (`L1367–L1450`) | Protected GPS updater endpoint for drivers / `bus_simulator.py`. |

---

## 3. Core Code Snippets

### Querying `LiveBuses` via the `route_id-index` GSI (`L444–L456`)
```python
if route_id:
    resp = table.query(
        IndexName=ROUTE_ID_GSI_NAME,
        KeyConditionExpression=Key("route_id").eq(route_id),
    )
else:
    resp = table.scan()
buses = [from_decimal(item) for item in resp.get("Items", [])]
```

### Publishing Alerts to AWS SNS with Filterable Attributes (`L554–L571`)
```python
resp = aws._sns_client.publish(
    TopicArn=topic_arn,
    Subject=subject[:100],
    Message=message,
    MessageAttributes={
        "route_id": {"DataType": "String", "StringValue": route_id or "ALL"},
        "route_number": {"DataType": "String", "StringValue": route_number or "ALL"},
        "alert_type": {"DataType": "String", "StringValue": alert_type},
        "severity": {"DataType": "String", "StringValue": severity},
    },
)
```

### ALB Health Check Endpoint (`L858–L874`)
```python
@app.route("/health", methods=["GET"])
def health() -> Any:
    info = aws.status_info()
    return jsonify({
        "status": "healthy",
        "service": "city-bus-route-tracker",
        "aws_connected": info["aws_connected"],
        "mode": "aws" if info["aws_connected"] else ("local_preview" if info["demo_mode"] else "degraded"),
        "region": AWS_REGION,
        "timestamp": utc_now_iso(),
    }), 200
```

---

## 4. Running the Backend

**Local preview (no AWS credentials needed):**
```bash
.venv/bin/python3 app.py
# or with Gunicorn (single worker keeps in-memory preview store consistent)
.venv/bin/gunicorn -w 1 --threads 4 -b 127.0.0.1:5000 app:app
```

**Production (AWS EC2 + DynamoDB + SNS):**
```bash
python3 aws_setup.py --seed --create-admin
gunicorn -w 3 -b 127.0.0.1:5000 app:app
```
