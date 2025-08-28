# elastic-service.ts
- multiInsertESServer()
- use:
- parameter
  - elasticUrl: string,
  - chunks: ParsedIdIndex[],
  - onResult: (hit: any, stats: string) => Promise<void>


# file-utils.ts
- writeIdIndexCSV()
- use: Write to csv
- parameter
  -data
  -filPath



# Flow
- main()
- insertSummaryIntoESServer()
- multiGetPatentInfo()
  - connectElastic()


# To do list
- https://raymondhouch.com/lifehacker/digital-workflow/n8n-beginner-guide/
- https://blog.csdn.net/uestczhangyao/article/details/138575493
- mcp context7 docker desktop
- https://peihsinsu.gitbooks.io/docker-note-book/content/dockerfile-env-vs-arg.html
- https://medium.com/%E4%B8%80%E5%80%8B%E5%B0%8F%E5%B0%8F%E5%B7%A5%E7%A8%8B%E5%B8%AB%E7%9A%84%E9%9A%A8%E6%89%8B%E7%AD%86%E8%A8%98/docker-%E5%AD%B8%E7%BF%92%E7%AD%86%E8%A8%98-docker%E6%8C%87%E4%BB%A4%E4%BD%BF%E7%94%A8%E8%AC%9B%E8%A7%A3-9040d9de4677




# pib note
## 137590
- US Fix
```HTML
<claim id="CLM-00003" num="00003">
  <claim-text><b data-diff-node="del" data-operation-index="15"><del data-operation-index="15" class="ltc-diff visibility-hidden">3</del></b><del data-operation-index="15" class="ltc-diff visibility-hidden">.</del><ins data-operation-index="15" class="ltc-diff">3.</ins> The LED lamp of <claim-ref idref="CLM-00001">claim 1</claim-ref>, further comprising:
<claim-text>a reflective surface, which is spaced apart from the side surface of the optical wavelength converting portion; and</claim-text><claim-text>a cover member that covers at least a part of the optical wavelength converting portion,</claim-text><claim-text>wherein the refractive index of the cover member is different from that of the optical wavelength converting portion.</claim-text></claim-text></claim>
```
- TW OK
```HTML
<claim dependency="dependent-claim">
  <claim-text>如申請專利範圍第1項所述之一種人機互動傳達數位內容之方法，該
    <del data-operation-index="1" class="ltc-diff">操作者可經由物理或非物理方式向該人機互動模組進行操作者指令表達。
    </del>
  </claim-text>
</claim>
```

- EP OK
```HTML
<claim id="c-en-01-0002" num="0002">
  <claim-text>The beer maker of claim 1, wherein the beer extractor includes:
    <claim-text>a beer extraction flow path (61) connected to the main flow path (2); and</claim-text>
    <claim-text>a beer extraction valve (62) connected to the beer extraction flow path (61).</claim-text>
  </claim-text>
</claim>
```

- CN Fix
```HTML
<br> <------
<business:claim id="cl0002" num="0002"><business:claimtext><del data-operation-index="13" class="ltc-diff">3.</del><ins data-operation-index="13" class="ltc-diff visibility-hidden">2.</ins>根据权利要求<del data-operation-index="15" class="ltc-diff">2所</del><ins data-operation-index="15" class="ltc-diff visibility-hidden">1所</ins>述的方法，其特征在于，所述认证请求中携带有所述参保用户的用户信息，所述确定出所述参保用户对应所述风湿性心脏瓣膜病的目标疾病等级之后，所述方法还包括：</business:claimtext><business:claimtext>生成与所述目标疾病等级匹配的疾病标签，所述疾病标签用于标识所述参保用户对应所述风湿性心脏瓣膜病的所述目标疾病等级；</business:claimtext><business:claimtext>从所述认证请求中获取所述参保用户的用户信息，并将所述疾病标签与所述用户信息关联存储至数据库中。</business:claimtext></business:claim>
```


- JP Fix
```HTML
<pat:claim>
  <br> <-------
  <pat:claimnumber data-diff-node="del" data-operation-index="3"><del data-operation-index="3" class="ltc-diff">2</del></pat:claimnumber><pat:claimtext><del data-operation-index="3" class="ltc-diff">
  前記</del><ins data-operation-index="3" class="ltc-diff visibility-hidden"></ins><com:u com:ustyle="Single"><ins data-operation-index="3" class="ltc-diff visibility-hidden">前記</ins>第１の文書データには、ＸＢＲＬ（eXtensible Business Reporting Language）が用いられて<del data-operation-index="5" class="ltc-diff">いる</del><ins data-operation-index="5" class="ltc-diff visibility-hidden">おり</ins>、<del data-operation-index="7" class="ltc-diff">請求項１に</del></com:u><ins data-operation-index="7" class="ltc-diff visibility-hidden"></ins><com:u com:ustyle="Single"><ins data-operation-index="7" class="ltc-diff visibility-hidden">前</ins>記<del data-operation-index="9" class="ltc-diff">載の文書データ生成装置。
</del></com:u></pat:claimtext></pat:claim>
```

- KR Fix
```HTML
<pat:claimnumber data-diff-node="del" data-operation-index="1">
  <br>  <--------
  <del data-operation-index="1" class="ltc-diff">2</del>
</pat:claimnumber>
```

# Total model

```
  "distinctUserIds": [
    {
      "model": "gemma3:27b"
    },
    {
      "model": "gpt-4.1-mini"
    },
    {
      "model": "gpt-4o"
    },
    {
      "model": "gpt-4o-mini"
    },
    {
      "model": "grok-2-1212"
    },
    {
      "model": "mistral-small-3.1-24b-instruct-2503"
    },
    {
      "model": "qwen3-30b-a3b"
    },
    {
      "model": "qwen3-30b-a3b-mlx"
    },
    {
      "model": "qwq:latest"
    }
  ]
```

| 日期         | 模型名稱                                | Input 價格 (\$/1M tokens) | Output 價格 (\$/1M tokens) | 備註                                    |
| ---------- | ----------------------------------- | ----------------------- | ------------------------ | ------------------------------------- |
| 2025-03-13 | gemma3:27b                          | 0.10                    | 0.20                     | DeepInfra / IntellectualLead 等報價，價格穩定 |
| 2025-03-13 | gpt-4.1-mini                        | 0.40                    | 1.60                     | OpenAI 公告價格，穩定                        |
| 2025-03-13 | gpt-4o                              | 2.5                     | 10.0                     | 官方未公開詳細價格                             |
| 2025-03-13 | gpt-4o-mini                         | 0.15                    | 0.60                     | OpenAI 官網價格                           |
| 2025-03-13 | grok-2-1212                         | 2.00                    | 10.00                    | xAI 官方價格，2025/03 起穩定                  |
| 2025-03-13 | mistral-small-3.1-24b-instruct-2503 | 0.0001                  | 0.0003                   | Helicone 資料，價格穩定                      |
| 2025-03-13 | qwen3-30b-a3b                       | 0.15                    | 0.6                      | 未查到官方價格                               |
| 2025-03-13 | qwen3-30b-a3b-mlx                   | 0.15                    | 0.6                      | 未查到官方價格                               |
| 2025-03-13 | qwq\:latest                         | 0.66                    | 1.00                     | Cloudflare Workers AI 公告價格            |
