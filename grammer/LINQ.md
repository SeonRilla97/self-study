# LINQ (C# 7.3 / .NET Framework 4.7.2)

`using System.Linq;`

## 1. 거르기 → 바꾸기 → 정렬

```csharp
var lst = new List<string> { "design", "docs", "api" };

var lstResult = lst
    .Where(psz => psz.StartsWith("d"))   // 조건 맞는 것만
    .Select(psz => psz.ToUpper())        // 하나씩 변환
    .OrderBy(psz => psz)                 // 정렬 (역순: OrderByDescending)
    .ToList();                           // DESIGN, DOCS
```

## 2. 값 하나 얻기

```csharp
int nCnt = lst.Count(psz => psz.StartsWith("d"));   // 2
bool bAny = lst.Any(psz => psz == "api");           // true
string pszFirst = lst.FirstOrDefault();             // design (없으면 null)
int nSum = new[] { 1, 2, 3 }.Sum();                 // 6
```

## 3. 묶기

```csharp
foreach (var grp in lst.GroupBy(psz => psz[0]))
    Console.WriteLine($"{grp.Key}: {string.Join(", ", grp)}");
// d: design, docs
// a: api
```

## 4. 실행 시점

```csharp
var query = lst.Where(psz => psz.StartsWith("d"));   // 아직 실행 안 됨
var lstSnap = lst.Where(psz => psz.StartsWith("d")).ToList();  // 지금 실행, 고정

lst.Add("deploy");
// query   → design, docs, deploy (foreach 할 때 계산)
// lstSnap → design, docs
```

- 지금 값으로 고정하려면 `ToList()` / `ToArray()`
- `Count`, `Any`, `First`, `Sum`은 바로 실행
