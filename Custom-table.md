See https://github.com/thingsboard/thingsboard/blob/66d4f010e86ab781304ba76c4aa8da91168d4ab5/ui-ngx/src/app/modules/home/components/widget/lib/entity/entities-table-widget.component.html

```html
<!-- Exposing maxPages$ to the template using *ngIf and local variable -->
<div *ngIf="maxPages$ | async as maxPages">

  <!-- Display Paginated Items -->
  <div *ngFor="let item of paginatedItems$ | async">{{ item.label }} {{ item.value }}</div>

  <!-- Pagination Controls -->
  <div class="pagination-controls">
    <button (click)="currentPage.next(1)" [disabled]="currentPage.value === 1">First</button>
    <button (click)="currentPage.next(currentPage.value - 1)" [disabled]="currentPage.value === 1">Previous</button>
    <span>Page {{currentPage.value}} of {{maxPages}}</span>
    <button (click)="currentPage.next(currentPage.value + 1)" [disabled]="currentPage.value === maxPages">Next</button>
    <button (click)="currentPage.next(maxPages)" [disabled]="currentPage.value === maxPages">Last</button>
  </div>

  <!-- Jump to Specific Page -->
  <div class="jump-controls">
    <input type="number" [(ngModel)]="jumpPage" min="1" [max]="maxPages">
    <button (click)="goToPage(jumpPage)">Go</button>
  </div>

</div>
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