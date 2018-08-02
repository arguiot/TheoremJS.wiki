# Installation
## Node (recommended)
Type the following command in a terminal
```bash
[sudo] npm i theorem.js
```
Then open your favorite code editor:
```js
const t = require("theorem.js");
/* Start coding here */
```
## Browser
At the end of your `<body>` tag:
```html
<!-- BigNumber -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/bignumber.js/7.2.1/bignumber.min.js" charset="utf-8"></script>
<!-- TheoremJS -->
<script src="https://unpkg.com/theorem.js" charset="utf-8"></script>
<!-- Your scripts -->
```
In your script:
```js
const t = new TheoremJS()
```
# Configuration
Access to the BigNumber configuration like that:
```js
t.config(OBJ) // => BigNumber.config(OBJ)
```