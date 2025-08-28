# ASP.NET MVC 架構與 Lifecycle 教學

## 🧬 ASP.NET MVC Lifecycle 簡介

ASP.NET MVC 採用 Model-View-Controller 設計模式，具有清晰的請求處理流程。其完整的生命週期如下：

```text
Request (HTTP) --> Routing --> Controller Initialization --> Action Execution --> Result Execution --> Response
```

---

## 🔁 Lifecycle 詳細步驟

### 1. Application Start

* 僅在應用啟動時執行一次
* 執行 `Global.asax.cs` 中的 `Application_Start()`
* 註冊 Route、Filter、Bundle 等設定

```csharp
protected void Application_Start()
{
    AreaRegistration.RegisterAllAreas();
    RouteConfig.RegisterRoutes(RouteTable.Routes);
    FilterConfig.RegisterGlobalFilters(GlobalFilters.Filters);
}
```

### 2. Routing (URL Routing)

* 依據 Route Table 決定導向哪個 Controller 和 Action

```csharp
routes.MapRoute(
    name: "Default",
    url: "{controller}/{action}/{id}",
    defaults: new { controller = "Home", action = "Index", id = UrlParameter.Optional }
);
```

### 3. Controller Initialization

* 找到對應的 Controller 類別並建立實例
* 可使用 DI 注入依賴

### 4. Action Method Execution

* 執行 Controller 中對應的 Action 方法
* 執行 `ActionFilters`（如有）

```csharp
public class HomeController : Controller
{
    public ActionResult Index()
    {
        return View();
    }
}
```

### 5. Model Binding

* 自動將 HTTP 的參數轉成 Action 方法的參數或物件

```csharp
public ActionResult Submit(UserModel model)
```

### 6. Action Filters（可選）

* 執行各種 Filter：

  * `OnActionExecuting`
  * `OnActionExecuted`
  * `OnResultExecuting`
  * `OnResultExecuted`

### 7. Result Execution（View、JSON）

* 回傳 ActionResult（ViewResult, JsonResult, RedirectResult...）
* ViewEngine 渲染 .cshtml 或序列化成 JSON

```csharp
return View("Index");
return Json(data);
return Redirect("Home/Index");
```

### 8. Response

* 將結果包裝成 HTTP Response 回傳至瀏覽器

---

## 🧩 Filter Pipeline 類型

| Filter 類型           | 功能說明            |
| ------------------- | --------------- |
| AuthorizationFilter | 驗證身份與授權         |
| ActionFilter        | Action 執行前後邏輯處理 |
| ResultFilter        | View 執行前後邏輯處理   |
| ExceptionFilter     | 錯誤處理            |

---

## ✉️ 前端資料傳入流程

### 前端資料來源

1. 表單送出 (form):

```html
<form method="post" action="/User/Create">
  <input name="Name" />
  <input name="Email" />
  <button type="submit">Submit</button>
</form>
```

2. AJAX 傳送 JSON:

```js
fetch('/User/Create', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ Name: 'Tim', Email: 'tim@example.com' })
});
```

### MVC 後端處理流程

1. **接收請求來源：**

   * Route path
   * Query string
   * Form fields
   * JSON body

2. **Model Binding（模型繫結）：**

   * 將前端送來的資料綁定到 Controller 方法參數

#### 基本型別綁定

```csharp
[HttpPost]
public ActionResult SaveUser(string name, string email)
```

#### 模型類別綁定

```csharp
public class UserViewModel {
    public string Name { get; set; }
    public string Email { get; set; }
}

[HttpPost]
public ActionResult SaveUser(UserViewModel model)
```

3. **Model 驗證（使用 DataAnnotations）：**

```csharp
public class UserViewModel {
    [Required]
    [StringLength(50)]
    public string Name { get; set; }

    [EmailAddress]
    public string Email { get; set; }
}

[HttpPost]
public ActionResult SaveUser(UserViewModel model)
{
    if (!ModelState.IsValid)
    {
        return View(model);
    }
    // 儲存資料...
}
```

4. **回傳結果**（View / Json）：

```csharp
return View();
return Json(new { success = true });
```

---

## ✅ 全流程總結

```text
1. 前端送出資料（form / ajax）
       ↓
2. HTTP Request 抵達 ASP.NET MVC
       ↓
3. Model Binding 將資料轉換成方法參數或模型類別
       ↓
4. Model Validation 驗證模型是否合法
       ↓
5. Controller Action 執行商業邏輯
       ↓
6. 回傳 View / JSON 結果給前端
```

---

如需可視化流程，也可補充 Mermaid 圖示版本。
