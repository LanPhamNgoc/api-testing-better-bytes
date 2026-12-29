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
## status code: 200 (thiếu dữ liệu trường description, priority)
## Response body: 
{
    "url": {
        "scheme": "https",
        "subdomain": "material",
        "domain": "playwrightvn.com",
        "path": "/api/01-information.php",
        "query_parameters": {
            "academy": "better_bytes",
            "course": "api_testing"
        },
        "fragment": "Not available server-side. Fragments (#) are client-side only and not sent to server."
    },
    "method": "PUT",
    "headers": {
        "Host": "material.playwrightvn.com",
        "Cache-Control": "no-cache",
        "postman-token": "31c569e8-6746-49b0-8ba4-8ac673f93a6e",
        "Content-Type": "application/json",
        "Content-Length": "54",
        "User-Agent": "PostmanRuntime/2.21.0",
        "Accept": "*/*",
        "Accept-Encoding": "gzip, deflate, br"
    },
    "body": {
        "id": "52",
        "title": "Danh muc(da sua)"
    }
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
