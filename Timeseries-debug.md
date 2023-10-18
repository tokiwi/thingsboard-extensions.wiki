```javascript
self.onInit = function() {
    const data = self.ctx.data;
    
    console.log('data', data);
    
    for (const item of data) {
        console.log('item', item, item.data[0]);
    }

    for (var i=0; i < self.ctx.datasources.length; i++) {
        var tbDatasource = self.ctx.datasources[i];
    }    
}

self.onDataUpdated = function() {
}

self.onDestroy = function() {
}
```