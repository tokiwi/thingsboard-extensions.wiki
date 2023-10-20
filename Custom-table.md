See https://github.com/thingsboard/thingsboard/blob/66d4f010e86ab781304ba76c4aa8da91168d4ab5/ui-ngx/src/app/modules/home/components/widget/lib/entity/entities-table-widget.component.html

```html
<section class="device-details-root">
    <div class="device-details-title">
        <div class="device-details-left">
            <div class="device-details-chevron"></div>
            <img src="https://placehold.co/35x50/orange/white.png" alt="">
            <div class="device-details-name">
                <p>Pompe à chaleur air-eau 1</p>
                <p>ID 202390</p>
            </div>
        </div>
        <div class="device-details-right">
            <p>Commandes</p>
        </div>
    </div>
    <div class="device-details-informations">
        <div class="device-details-informations-grid">
            <div *ngFor="let telemetry of (telemetries$ | async)">
                <p>{{ telemetry.label }}</p>
                <p>{{ telemetry.value }} {{ telemetry.unit }}</p>
            </div>
            <div>
                <p>Température</p>
                <p>30.2 °C</p>
            </div>
            <div>
                <p>Consigne</p>
                <p>33.5 °C</p>
            </div>
            <div>
                <p>Production</p>
                <p>0 kWh</p>
            </div>
            <div>
                <p>Criticité</p>
                <div class="device-details-criticite">
                    <div class="device-details-point" style="background: #FF4B00;"></div>
                    <p class="device-details-criticite">Critique</p>
                </div>
            </div>
            <div>
                <p>Mode</p>
                <p>Protection</p>
            </div>
        </div>
    </div>
</section>
```

```js
let telemetries$;
let paginatedItems$;

let itemsPerPage = 5;
let currentPage
let jumpPage;
let maxPages$;

self.onInit = function() {
    telemetries$ = self.ctx.rxjs.of([
        {
            label: 'Item 1',
            value: "foo",
        },
        {
            label: 'Item 2',
            value: "bar",
        },
        {
            label: 'Item 3'
        },
        {
            label: 'Item 4'
        },
        {
            label: 'Item 5'
        },
        {
            label: 'Item 6'
        },
        {
            label: 'Item 7'
        },
        {
            label: 'Item 8'
        },
        {
            label: 'Item 9'
        },
        {
            label: 'Item 10'
        },
        {
            label: 'Item 11'
        },
        // ... Add as many items as you want for testing
    ]);
    //telemetries$ = new self.ctx.rxjs.BehaviorSubject();
    
    let telemetries = [];

    for (const item of self.ctx.data) {
        if (item.data && item.data.length && item.data[0][0]) {
            let telemetry = {
                value: item.data[0][1],
                label: item.dataKey.label,
                unit: item.dataKey.units,
            };
            telemetries.push(telemetry);
        }
    }

    console.log('[Device details] telemetries', telemetries);

    //telemetries$.next(telemetries);
    
    currentPage = new self.ctx.rxjs.BehaviorSubject(1);
    jumpPage = 1;

    paginatedItems$ = currentPage.pipe(
        self.ctx.rxjs.withLatestFrom(telemetries$),
        self.ctx.rxjs.map(([currentPage, items]) => {
            console.log('paginatedItems$', currentPage, items);
            const start = (currentPage - 1) * itemsPerPage;
            const end = start + itemsPerPage;
            console.log(items.slice(start, end));
            return items.slice(start, end);
        })
    );

    maxPages$ = telemetries$.pipe(
        self.ctx.rxjs.map(items => Math.ceil(items.length /
            itemsPerPage))
    );

    self.ctx.$scope.paginatedItems$ = paginatedItems$;
    self.ctx.$scope.currentPage = currentPage;
    self.ctx.$scope.maxPages$ = maxPages$;

    self.ctx.$scope.goToPage = (page) => {
        maxPages$.subscribe(maxPages => {
            if (page >= 1 && page <= maxPages) {
                currentPage.next(page);
            } else {
                //alert('Invalid page number');
            }
        });
    };
}

self.onDataUpdated = function() {

    let telemetries = [];

    for (const item of self.ctx.data) {
        if (item.data && item.data.length && item.data[0][0]) {
            let telemetry = {
                value: item.data[0][1],
                label: item.dataKey.label,
                unit: item.dataKey.units,
            }
            telemetries.push(telemetry);
        }
    }
    
    //console.log('[Device details] telemetries', telemetries);

    //telemetries$.next(telemetries);

    //self.ctx.$scope.telemetries$ = telemetries$;
}

self.onDestroy = function() {}
```