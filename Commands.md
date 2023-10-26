## Initial version
```javascript
let $injector = widgetContext.$scope.$injector;
let customDialog = $injector.get(widgetContext.servicesMap
    .get('customDialog'));
let entityService = $injector.get(widgetContext.servicesMap
    .get('entityService'));
let assetService = $injector.get(widgetContext.servicesMap
    .get('assetService'));
let deviceService = $injector.get(widgetContext.servicesMap
    .get('deviceService'));
let attributeService = $injector.get(widgetContext
    .servicesMap.get('attributeService'));
let entityRelationService = $injector.get(widgetContext
    .servicesMap.get('entityRelationService'));

openEditEntityDialog();

function openEditEntityDialog() {
    customDialog.customDialog(htmlTemplate,
        EditEntityDialogController).subscribe();
}

function EditEntityDialogController(instance) {
    let vm = instance;

    vm.entityName = entityName;
    vm.entityLabel = entityLabel;
    vm.entityType = entityId.entityType;
    vm.attributes = {};
    vm.entity = {};
    vm.commands = [{
        "label": "Dummy command",
        "attributeKey": "_DUMMY_COMMAND",
        "value": "dummyValue"
    }];

    getEntityInfo();

    vm.cancel = function() {
        vm.dialogRef.close(null);
    };

    function getEntityAttributes(attributes) {
        for (var i = 0; i < attributes.length; i++) {
            if (attributes[i].key === 'COMMAND_MAPPING') {
                let commands = JSON.parse(attributes[i]
                    .value);
                for (const [commandKey,
                        commandValue
                    ] of Object.entries(
                        commands)) {
                    vm.commands.push({
                        "label": commandKey,
                        "attributeKey": commandKey,
                        "value": commandValue
                    });
                }
            } else {
                vm.attributes[attributes[i].key] =
                    attributes[i].value;
            }
        }
    }

    function getEntityInfo() {
        widgetContext.rxjs.forkJoin([
            attributeService.getEntityAttributes(
                entityId, 'SERVER_SCOPE'),
            entityService.getEntity(entityId
                .entityType, entityId.id)
        ]).subscribe(
            function(data) {
                getEntityAttributes(data[0]);
                vm.entity = data[1];
            }
        );
    }

    vm.executeCommand = function(command) {
        let attributeUpdate = [{
            key: command.attributeKey,
            value: command.value
        }];

        attributeService.saveEntityAttributes(entityId,
                "SERVER_SCOPE", attributeUpdate)
            .subscribe(() => {
                // Handle success, maybe refresh attributes or provide feedback to the user
            }, error => {
                // Handle error
            });
    };
}
```

```html
<mat-toolbar fxLayout="row" color="primary">
    <h2>Send command to {{entityLabel}}</h2>
    <span fxFlex></span>
    <button mat-icon-button (click)="cancel()"
        type="button">
        <mat-icon class="material-icons">close</mat-icon>
    </button>
</mat-toolbar>
<mat-progress-bar color="warn" mode="indeterminate"
    *ngIf="isLoading$ | async">
</mat-progress-bar>

---
<div fxLayout="column" *ngIf="commands.length > 0">
    <h3>Commands</h3>
    <div fxLayout="row" fxLayoutGap="8px"
        fxLayout.xs="column" fxLayoutGap.xs="0">
        <button mat-raised-button
            *ngFor="let command of commands"
            (click)="executeCommand(command)">
            {{command.label}}
        </button>
    </div>
</div>

<div mat-dialog-actions fxLayout="row"
    fxLayoutAlign="end center">
    <button mat-button color="primary" type="button"
        [disabled]="(isLoading$ | async)" (click)="cancel()"
        cdkFocusInitial>
        Cancel
    </button>
</div>
```

```css
.edit-entity-form .boolean-value-input {
    padding-left: 5px;
}

.edit-entity-form .boolean-value-input .checkbox-label {
    color: rgba(0,0,0,0.54);
    font-size: 12px;
}
```

## New version

```javascript
let $injector = widgetContext.$scope.$injector;
let customDialog = $injector.get(widgetContext.servicesMap
    .get('customDialog'));
let entityService = $injector.get(widgetContext.servicesMap
    .get('entityService'));
let assetService = $injector.get(widgetContext.servicesMap
    .get('assetService'));
let deviceService = $injector.get(widgetContext.servicesMap
    .get('deviceService'));
let attributeService = $injector.get(widgetContext
    .servicesMap.get('attributeService'));
let entityRelationService = $injector.get(widgetContext
    .servicesMap.get('entityRelationService'));

openEditEntityDialog();

function openEditEntityDialog() {
    customDialog.customDialog(htmlTemplate,
      EditEntityDialogController).subscribe();
}

function EditEntityDialogController(instance) {
    let vm = instance;

    vm.entityName = entityName;
    vm.entityLabel = entityLabel;
    vm.entityType = entityId.entityType;
    vm.attributes = {};
    vm.entity = {};
    vm.commands = [];

    vm.telemetries = [];

    getEntityInfo();

    vm.cancel = function () {
        vm.dialogRef.close(null);
    };

    function getEntityAttributes(attributes) {
        console.log('getEntityAttributes', attributes);

        for (var i = 0; i < attributes.length; i++) {
            if (attributes[i].key === 'COMMAND_MAPPING') {
                let commands = /*JSON.parse(attributes[i]
                    .value)*/attributes[i].value;

                for (const [commandKey, commandValue]
                        of Object.entries(commands)
                ) {
                    vm.commands.push({
                      "label": commandKey,
                      "attributeKey": commandKey,
                      "value": commandValue
                    });
                }
            } else {
              vm.attributes[attributes[i].key] =
                attributes[i].value;
            }
        }

        // Commands or asset telemetries
        for (var telemetry
                of Object.values(attributes[1].value)
        ) {
            var value = {};
            
            for (var [key, val] of Object.entries(telemetry)) {
                // Add corresponding command with it
                if (key === "command_name") {
                    for (const command of vm.commands) {
                        if (command.attributeKey === val) {
                            value["commandObj"] = command;
                            break;
                        }
                    }
                }
            
                // Object to array of key-value pairs
                if (typeof val === "object") {
                    const flatMap = [];
                    
                    for (var [innerKey, innerVal]
                        of Object.entries(val)
                    ) {
                        flatMap.push([innerKey, innerVal])
                    }
                    
                    value[key] = flatMap;
                } else {
                    value[key] = val;
                }
            }
            
            vm.telemetries.push(value);
        }
    }
    
    console.log("Telemetries", vm.telemetries);

    function getEntityInfo() {
        widgetContext.rxjs.forkJoin([
            attributeService.getEntityAttributes(
                entityId, 'SERVER_SCOPE'),
            entityService.getEntity(entityId
                .entityType, entityId.id)
        ]).subscribe(
            function (data) {
                getEntityAttributes(data[0]);
                vm.entity = data[1];
            }
        );
    }

    vm.executeCommand = function (command) {
        let attributeUpdate = [{
            key: command.attributeKey,
            value: command.value
        }];

        attributeService.saveEntityAttributes(entityId,
            "SERVER_SCOPE", attributeUpdate)
            .subscribe(() => {
                // Handle success, maybe refresh
                // attributes or provide feedback to the user
            }, error => {
            // Handle error
            });
    };
 }
```

```html
<mat-toolbar fxLayout="row" color="primary">
    <h2>Send command to {{entityLabel}}</h2>
    <span fxFlex></span>
    <button mat-icon-button (click)="cancel()"
        type="button">
        <mat-icon class="material-icons">close</mat-icon>
    </button>
</mat-toolbar>
<mat-progress-bar color="warn" mode="indeterminate"
    *ngIf="isLoading$ | async">
</mat-progress-bar>

<div
    class="overlay-test"
    fxLayout="column"
    *ngIf="commands.length > 0"
>
    <h3>Asset Control Panel</h3>
    <div *ngFor="let t of telemetries">
        <label htmlFor="t.description">{{t.description}}</label>
        <ng-container *ngIf="t.command !== true; else command">
            <input
                *ngIf="t.unit === 'ENUM'; else notenum"
                name="t.description"
                value="{{t.valueMap[0][1] ?? ''}}"
                disabled
            />
            <ng-template #notenum>
                <input
                    type="number"
                    name="t.description"
                    value="{{t.range[0][1] ?? ''}}"
                    disabled
                />
            </ng-template>
        </ng-container>
        <ng-template #command>
            <select
                *ngIf="t.unit === 'ENUM'; else celsius"
                class="select"
                name="telemetry.description"
            >
                <option
                    *ngFor="let obj of t.valueMap"
                    value="obj[0]"
                >
                    {{obj[1]}}
                </option>
            </select>
            <ng-template #celsius>
                <input
                    type="number"
                    min="{{t.range[0][1]}}"
                    max="{{t.range[1][1]}}"
                    value="{{t.range[0][1] ?? ''}}"
                />
            </ng-template>
            <button
                *ngIf="t.commandObj !== undefined"
                mat-raised-button
                (click)="executeCommand(t.commandObj)"
            >
                {{t.commandObj.label}}
            </button>
        </ng-template>
    </div>
</div>

<div mat-dialog-actions fxLayout="row"
    fxLayoutAlign="end center">
    <button mat-button color="primary" type="button"
        [disabled]="(isLoading$ | async)" (click)="cancel()"
        cdkFocusInitial>
        Cancel
    </button>
</div>
```

```css
.edit-entity-form .boolean-value-input {
    padding-left: 5px;
}

.edit-entity-form .boolean-value-input .checkbox-label {
    color: rgba(0,0,0,0.54);
    font-size: 12px;
}

.overlay-test {
    position: relative;
    padding: 20px;
}

.select {
    position: relative;
    margin-left: 20px;
    padding: 10px 20px;
}
```