# maejangjipsa
매장집사 외식업 경영관리 도구

<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>매장집사 원가계산기</title>
<style>
body {
  font-family: sans-serif;
  background: #eff3ef;
  padding: 20px;
  color: #183c32;
}
main {
  max-width: 440px;
  margin: auto;
  background: white;
  padding: 25px;
  border-radius: 16px;
  box-shadow: 0 6px 20px #0001;
}
input, button {
  box-sizing: border-box;
  width: 100%;
  padding: 12px;
  margin: 8px 0 18px;
  font-size: 16px;
  border: 1px solid #ccc;
  border-radius: 8px;
}
button {
  background: #183c32;
  color: white;
  border: none;
  cursor: pointer;
}
#result {
  background: #eff3ef;
  padding: 20px;
  border-radius: 8px;
  font-size: 18px;
  white-space: pre-line;
}
</style>
</head>
<body>
<main>
  <h1>매장집사</h1>
  <h2>식재료 원가계산기</h2>
  <p>매출보다 중요한 것은 수익률입니다.</p>

  <form id="calculator">
    <label for="price">구매가격 (원)</label>
    <input id="price" type="number" min="0" required>

    <label for="weight">구매중량 (g)</label>
    <input id="weight" type="number" min="0.01" step="any" required>

    <label for="used">1인분 사용량 (g)</label>
    <input id="used" type="number" min="0" step="any" required>

    <label for="sale">메뉴 판매가격 (원)</label>
    <input id="sale" type="number" min="1" required>

    <button type="submit">원가 계산하기</button>
  </form>

  <div id="result" aria-live="polite">계산 결과가 표시됩니다.</div>
  <p>단일 식재료 기준 · 손질 손실 및 기타 비용 제외</p>
</main>

<script>
document.getElementById("calculator").addEventListener("submit", function(e) {
  e.preventDefault();
  const price = Number(document.getElementById("price").value);
  const weight = Number(document.getElementById("weight").value);
  const used = Number(document.getElementById("used").value);
  const sale = Number(document.getElementById("sale").value);
  const cost = price / weight * used;
  const rate = cost / sale * 100;

  document.getElementById("result").textContent =
    "1인분 원가: " + Math.round(cost).toLocaleString() + "원\n" +
    "해당 재료 원가율: " + rate.toFixed(1) + "%";
});
</script>
</body>
</html>
