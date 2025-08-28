# Aurelia 1 核心：生命週期與資料監聽

本文件旨在說明 Aurelia 1 中兩個核心概念：元件生命週期 (Component Lifecycle) 與資料變動的監聽機制。

---

## 1. 元件生命週期 (Component Lifecycle)

Aurelia 元件在其生命週期中，會依序觸發一系列方法，讓開發者可以在特定階段執行初始化、資料載入、DOM 操作或資源清理等任務。

### 生命週期方法總覽

以下是完整的生命週期方法，依照執行順序排列：

| 方法名稱 | 執行時機 / 主要用途 | 備註 |
| :--- | :--- | :--- |
| `constructor()` | **元件實例建立**：執行相依注入 (DI)，初始化內部屬性。 | 此時 View 還不存在。 |
| `created(owningView, myView)` | **View 實例建立**：元件與 View 已連結，但尚未進行資料綁定。 | 適合進行不依賴 `bindable` 資料的初始化。 |
| `bind(bindingContext, overrideContext)` | **資料綁定完成**：可存取父層傳入的 `@bindable` 資料。 | 適合處理依賴傳入資料的邏輯。 |
| `activate(params, routeConfig)` | **路由進入 (可選)**：在 `bind` 後、`attached` 前執行。 | **僅由 Router 觸發**。非同步 `Promise` 會被等待，是載入頁面資料的最佳時機。 |
| `attached()` | **掛載至 DOM**：元件的 HTML 元素已附加到 DOM。 | 可安全地進行 DOM 操作 (如 JQuery、圖表庫初始化)。 |
| `detached()` | **從 DOM 移除**：元件的 HTML 元素從 DOM 中被移除。 | 適合用來解除手動建立的事件監聽、計時器等。 |
| `unbind()` | **解除資料綁定**：與 `bind` 相對，在銷毀前解除所有資料綁定。 | 適合進行最終的資源清理。 |

### 完整生命週期流程圖

```
constructor()
     ↓
  created()
     ↓
   bind()
     ↓
activate()  <-- (僅在 Router 導航時觸發)
     ↓
 attached()
     ↓
 [元件顯示與互動中]
     ↓
 detached()
     ↓
  unbind()
```

---

## 2. 資料監聽與副作用 (`xxxChanged`)

當需要回應資料變化並執行某些操作 (稱為副作用，Side Effect) 時，`xxxChanged` 是最直接的方法。

### `xxxChanged` 是什麼？

針對任何以 `@bindable` 裝飾的屬性，只要建立一個名為 `<propertyName>Changed` 的方法，當該屬性值改變時，此方法就會被自動呼叫。

**範例：**

```typescript
import { bindable } from 'aurelia-framework';

export class MyComponent {
  @bindable public pageSize: number;

  /**
   * 當 this.pageSize 的值被外部或內部改變時，此方法會自動執行
   * @param newValue 新值
   * @param oldValue 舊值
   */
  public pageSizeChanged(newValue: number, oldValue: number): void {
    console.log(`Page size changed from ${oldValue} to ${newValue}`);
    this.refreshData(); // 觸發副作用，例如重新載入資料
  }

  private refreshData(): void {
    // ... 根據新的 pageSize 請求資料 ...
  }
}
```

### `xxxChanged` vs. `@computedFrom`

這兩者都與屬性相關，但用途完全不同：

| 比較項目 | `xxxChanged` | `@computedFrom` |
| :--- | :--- | :--- |
| **目的** | **副作用處理** | **衍生資料計算 (快取)** |
| **回傳值** | 無 (void) | 必須回傳一個計算後的值 |
| **操作** | 可執行非同步、API 請求、修改其他狀態等 | **嚴禁副作用**，僅能根據依賴的屬性同步回傳結果 |
| **範例** | `pageSizeChanged()` | `get fullName()` |

### 注意事項

- **淺層監聽**：`xxxChanged` 只會對屬性的**引用**或**基本型別值**的變化做出反應。如果屬性是一個陣列或物件，直接修改其內部內容 (如 `myArray.push(item)`) **不會**觸發 `Changed` 方法。
- **深層監聽**：若需監聽物件內部或陣列內容的變化，應使用 Aurelia 的 `BindingEngine` 進行觀察。

---

## 3. 總結與應用策略

| 功能 | 最佳應用場景 |
| :--- | :--- |
| **`activate()`** | **路由頁面**：透過 URL 參數非同步載入頁面所需的主要資料。 |
| **`attached()`** | **DOM 操作**：初始化需要存取 DOM 元素的第三方函式庫 (如圖表、地圖)。 |
| **`xxxChanged()`** | **資料驅動**：當父元件傳入的資料或內部狀態改變時，觸發對應的邏輯 (如更新、重載)。 |
| **重新初始化** | 若元件非透過路由載入，可透過切換 `if.bind` 的值來強制銷毀並重建元件，以達到重新初始化的效果。 |
