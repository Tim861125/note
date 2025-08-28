ASP.NET Core 模型繫結錯誤處理指南
在 ASP.NET Core MVC 中，若 DataBind 時資料型別轉換失敗導致 Action 接收到 null，且無明確錯誤訊息，可能是模型繫結（Model Binding）過程中的錯誤被靜默處理。以下整理快速診斷與解決方法，幫助捕捉型別轉換失敗的錯誤訊息。
1. 檢查 ModelState 是否包含錯誤
ASP.NET Core 會將模型繫結錯誤記錄在 ModelState 中，檢查 ModelState.IsValid 可獲取詳細錯誤。
[HttpPost]
public IActionResult YourAction([FromBody] YourModel model)
{
    if (!ModelState.IsValid)
    {
        var errors = ModelState.Values
            .SelectMany(v => v.Errors)
            .Select(e => e.ErrorMessage)
            .ToList();
        return BadRequest(new { Errors = errors });
    }
    return Ok(model);
}

說明：

ModelState.IsValid 為 false 表示繫結失敗。
遍歷 ModelState.Values 可取得錯誤訊息，如型別轉換失敗的詳細描述。
將錯誤回傳前端，方便調試。

2. 啟用詳細錯誤日誌
預設情況下，模型繫結錯誤不會詳細記錄到日誌，需配置日誌捕捉。
在 Program.cs 或 Startup.cs 中：
builder.Services.AddLogging(logging =>
{
    logging.AddConsole();
    logging.AddDebug();
    logging.SetMinimumLevel(LogLevel.Debug);
});

在 Action 中記錄錯誤：
[HttpPost]
public IActionResult YourAction([FromBody] YourModel model, ILogger<YourController> logger)
{
    if (!ModelState.IsValid)
    {
        foreach (var error in ModelState.Values.SelectMany(v => v.Errors))
        {
            logger.LogError("Model binding error: {ErrorMessage}", error.ErrorMessage);
        }
        return BadRequest(ModelState);
    }
    return Ok(model);
}

說明：

使用 ILogger 記錄錯誤，顯示型別轉換失敗原因。
日誌可輸出到控制台或檔案，方便排查。

3. 檢查前端傳送的資料格式
型別轉換失敗常因前端資料與後端模型型別不匹配，例如：

JSON 格式錯誤（如字串傳送到 int 欄位）。
缺少必要欄位或名稱大小寫不符。
[FromBody] 時，Content-Type 未設為 application/json。

檢查方法：

前端使用 console.log(JSON.stringify(data)) 檢視資料。
後端使用中介軟體攔截請求：

app.Use(async (context, next) =>
{
    if (context.Request.Method == "POST")
    {
        context.Request.EnableBuffering();
        using var reader = new StreamReader(
            context.Request.Body,
            encoding: System.Text.Encoding.UTF8,
            detectEncodingFromByteOrderMarks: false,
            leaveOpen: true);
        var body = await reader.ReadToEndAsync();
        Console.WriteLine($"Request Body: {body}");
        context.Request.Body.Position = 0;
    }
    await next.Invoke();
});

說明：

中介軟體記錄請求的 JSON 內容，檢查前端資料是否正確。

4. 明確指定模型屬性型別
確保模型屬性型別與前端資料一致：
public class YourModel
{
    public int Id { get; set; }
    public string Name { get; set; }
    public DateTime? CreatedAt { get; set; }
}

建議：

使用可為 null 型別（如 int?、DateTime?）處理空值。
若前端資料格式不一致，可用 string 接收後手動轉換。

5. 自訂模型繫結錯誤處理
配置全局錯誤處理，提供結構化錯誤訊息：
在 Program.cs 中：
builder.Services.Configure<ApiBehaviorOptions>(options =>
{
    options.InvalidModelStateResponseFactory = context =>
    {
        var errors = context.ModelState
            .Where(e => e.Value.Errors.Count > 0)
            .Select(e => new
            {
                Field = e.Key,
                Errors = e.Value.Errors.Select(error => error.ErrorMessage)
            })
            .ToList();
        return new BadRequestObjectResult(new
        {
            Message = "Validation failed",
            Errors = errors
        });
    };
});

說明：

返回結構化錯誤訊息，包含欄位名稱和具體錯誤。
前端可輕鬆解析並顯示錯誤。

6. 使用工具快速調試

Postman/Insomnia：模擬請求，檢查 JSON 格式。
瀏覽器開發者工具：檢視 Network 標籤，確認 Content-Type 和 Body。
Visual Studio 調試：設置斷點檢查 ModelState 和請求內容。

範例：前端與後端檢查流程
前端（JavaScript）：
const data = {
    id: "abc", // 故意傳送字串給 int
    name: "Test"
};

fetch('/YourController/YourAction', {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json'
    },
    body: JSON.stringify(data)
})
.then(response => response.json())
.then(result => console.log(result))
.catch(error => console.error(error));

後端（Action）：
[HttpPost]
public IActionResult YourAction([FromBody] YourModel model)
{
    if (!ModelState.IsValid)
    {
        var errors = ModelState.Values
            .SelectMany(v => v.Errors)
            .Select(e => e.ErrorMessage)
            .ToList();
        return BadRequest(new { Errors = errors });
    }
    return Ok(model);
}

public class YourModel
{
    public int Id { get; set; }
    public string Name { get; set; }
}

預期輸出：
{
  "Errors": [
    "The value 'abc' is not valid for Id."
  ]
}

總結

快速定位：檢查 ModelState 並記錄/返回錯誤訊息。
檢查前端：使用中介軟體或工具驗證請求內容。
改進錯誤處理：配置 ApiBehaviorOptions 提供清晰錯誤訊息。
預防措施：確保模型型別與前端資料一致，使用可為 null 型別。
