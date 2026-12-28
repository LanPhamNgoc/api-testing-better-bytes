# 1. Method: POST
## status code: 201
## Response body:
{
    "success": true,
    "todo": {
        "id": 52,
        "user_id": 1,
        "title": "Danh muc",
        "description": "Mo ta",
        "status": "pending",
        "priority": "high",
        "due_date": null,
        "created_at": "2026-12-28 14:13:49",
        "updated_at": "2026-12-28 14:13:49"
    }
}
# 2. GET: id=52
## status code: 200
## Respose body:
{
    "success": true,
    "todo": {
        "id": 52,
        "user_id": 1,
        "title": "Danh muc",
        "description": "Mo ta",
        "status": "pending",
        "priority": "high",
        "due_date": null,
        "created_at": "2026-12-28 14:13:49",
        "updated_at": "2026-12-28 14:13:49"
    }
}
# 3. PATCH: 
## status code: 200
## Response body: 
{
    "success": true,
    "todo": {
        "id": 52,
        "user_id": 1,
        "title": "Danh muc",
        "description": "Mo ta",
        "status": "completed",
        "priority": "high",
        "due_date": null,
        "created_at": "2026-12-28 14:13:49",
        "updated_at": "2026-12-28 14:19:51"
    }
}
# 4. PUT
## status code: 400 (thiếu dữ liệu trường description, priority)
## Response body: 
{
    "success": false,
    "message": "Todo ID is required"
}
# 5. DELETE
## status code: 200
## Response body:
{
    "success": true,
    "deleted": {
        "id": "52",
        "message": "Todo deleted successfully"
    }
}
# 6. GET
## status code: 404
## Response body: {
    "success": false,
    "message": "Todo not found"
}
