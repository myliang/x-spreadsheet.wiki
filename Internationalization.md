# npm
```javascript
import Spreadsheet from 'x-data-spreadsheet';
import zhCN from 'x-data-spreadsheet/dist/locale/zh-cn';

Spreadsheet.locale('zh-cn', zhCN);
new Spreadsheet(document.getElementById('xss-demo'));
```
# CDN
```html
<link rel="stylesheet" href="https://unpkg.com/x-data-spreadsheet@1.0.7/dist/xspreadsheet.css">
<script src="https://unpkg.com/x-data-spreadsheet@1.0.7/dist/xspreadsheet.js"></script>
<script src="https://unpkg.com/x-data-spreadsheet@1.0.7/dist/locale/zh-cn.js"></script>

<script>
  x.spreadsheet.locale('zh-cn');
</script>
```