```html
<div class="widget-container">
<ul id="iris-asset-nav">
    <ng-container *ngIf="rootEntity">
        <li> <!-- Just to indent the child -->
            <div class="iris-nav-title">
                <span (click)="onZoneChange(rootEntity, null)" style="cursor: pointer;">
                    {{ rootEntity.label }}
                </span>
                <span class="zone-warning-chip" style="background-color: purple"> <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24"><path fill="pink" d="M12 5.99L19.53 19H4.47L12 5.99M12 2L1 21h22L12 2zm1 14h-2v2h2v-2zm0-6h-2v4h2v-4z"/></svg> 2 </span>
            </div>
        </li>
    </ng-container>
    <ng-container *ngIf="tree$ | async as tree">
        <!-- Second Level: Iterate over the children of the root node -->
        <ng-container *ngFor="let floor of tree.children">
            <li> <!-- Just to indent the child -->
                <div class="iris-nav-title" [ngClass]="{'iris-nav-item-active': (floor.entity.id==activeFloorId)}">
                    <span (click)="onZoneChange(floor.entity, floor.entity)" style="cursor: pointer;">
                        {{ floor.entity.label }}
                    </span>
                    <span class="zone-warning-chip" style="background-color: purple"> <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24"><path fill="pink" d="M12 5.99L19.53 19H4.47L12 5.99M12 2L1 21h22L12 2zm1 14h-2v2h2v-2zm0-6h-2v4h2v-4z"/></svg> 2 </span>
                </div>
                <ul class="iris-navs-container">
                    <ng-container *ngFor="let zone of floor.children">
                        <li *ngIf="zone.entity !== undefined" class="iris-nav-item" [ngClass]="{'iris-nav-item-active': (zone.entity.id==activeZoneId)}">
                            <div *ngIf="getEntityAttributes(zone.entity.id) | async as entityAttributes" class="iris-nav-icon-container">
                                <!-- You can also display other attributes like SPACE_PICTURE and SPACE_TYPE if needed -->
                                <mat-icon *ngIf="entityAttributes['_INSTALLATION_TYPE'] == 'STO'">inventory_2</mat-icon>
                                <mat-icon *ngIf="entityAttributes['_INSTALLATION_TYPE'] == 'HPL & GRP'">thermostat</mat-icon>
                                <mat-icon *ngIf="entityAttributes['_INSTALLATION_TYPE'] == 'ZT'">eco</mat-icon>
                                <mat-icon *ngIf="entityAttributes['_INSTALLATION_TYPE'] == null">question_mark</mat-icon>
                                <!--{{ entityAttributes | json }}-->
                                <mat-icon>question_mark</mat-icon>
                            </div>
                            <span (click)="onZoneChange(zone.entity, floor.entity)" class="iris-nav-text-container" style="cursor: pointer;">
                                {{ zone.entity.label }}{{ zone.entity.name }}
                            </span>
                            <ng-container *ngIf="getEntityAttributes(zone.entity.id) | async as entityAttributes" class="iris-nav-icon-container">
                                <ng-container *ngSwitch="entityAttributes['ALRM_SEVERITY']">
                                    <span *ngSwitchCase="'critical" class="zone-warning-chip" style="background-color: red"> <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24"><path fill="pink" d="M12 5.99L19.53 19H4.47L12 5.99M12 2L1 21h22L12 2zm1 14h-2v2h2v-2zm0-6h-2v4h2v-4z"/></svg> 2 </span>
                                    <span *ngSwitchDefault class="zone-warning-chip" style="background-color: blue"> <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24"><path fill="pink" d="M12 5.99L19.53 19H4.47L12 5.99M12 2L1 21h22L12 2zm1 14h-2v2h2v-2zm0-6h-2v4h2v-4z"/></svg> 2 </span>
                                </ng-container>
                            </ng-container>
                        </li>
                        <div *ngIf="false">WTF {{zone | json}}</div>
                    </ng-container>
                </ul>
            </li>
        </ng-container>
    </ng-container>
</ul>
</div>
```

```javascript
let $injector = null;
let entityService = null;
let entityRelationService = null;
let attributeService = null;

let entityAttributes$ = null;

self.onInit = function() {
    $injector = self.ctx.$scope.$injector;

    entityRelationService = $injector.get(self.ctx
        .servicesMap.get('entityRelationService'));
    entityService = $injector.get(self.ctx.servicesMap
        .get('entityService'));
    attributeService = $injector.get(self.ctx
        .servicesMap.get('attributeService'));

    let rootEntity = null;
    let rootEntityId = {
        entityType: "ASSET",
        id: 'da264b50-60f9-11ee-b7e8-9fada878a42a'
    };
    let tbDatasource = self.ctx.datasources;
    if (tbDatasource && tbDatasource.length && tbDatasource[0]['entityId']) {
        rootEntity = tbDatasource[0].entity
        rootEntityId = rootEntity.id;
    }

    let params = self.ctx.stateController
        .getStateParams();
    if (params.selectedAsset) {
        rootEntityId = params.selectedAsset.entityId;
    }

    let levelsRelationQuery = {
        parameters: {
            rootId: rootEntityId.id,
            rootType: rootEntityId.entityType,
            direction: "FROM",
            maxLevel: 2
        },
        filters: [{
            relationType: "Contains",
            entityTypes: []
        }]
    };
    let levelRelations$ = entityRelationService
        .findByQuery(levelsRelationQuery);

    let levels$ = levelRelations$.pipe(
        self.ctx.rxjs.concatMap(relations => {
            if (!relations || relations.length === 0) {
                // Return an observable of an empty list
                return self.ctx.rxjs.of([]);
            }
            return entityService.getEntities(
                "ASSET", relations.map(r =>
                    r.to.id));
        })
    );

    let tree$ = self.ctx.rxjs.forkJoin({
        relations: levelRelations$,
        entities: levels$
    }).pipe(
        self.ctx.rxjs.map(data => {
            return createTree(rootEntityId.id,
                data.relations, data
                .entities);
        })
    );

    entityAttributes$ = new Map();

    self.ctx.$scope.rootEntity = rootEntity;
    self.ctx.$scope.tree$ = tree$;

    self.ctx.$scope.getEntityAttributes =
        getEntityAttributes;
    self.ctx.$scope.onZoneChange =
        onZoneChange;

    tree$.subscribe(leaf => console.log('leaf', leaf));

    function getEntityById(id, entities) {
        return entities.find(entity => entity.id.id === id);
    }

    function createTree(startId, relationships, entities) {
        const currentNode = {
            entity: getEntityById(startId, entities),
            children: []
        };

        const childrenRelationships = relationships.filter(rel => rel.from.id === startId);
        for (const rel of childrenRelationships) {
            const childNode = createTree(rel.to.id, relationships, entities);
            currentNode.children.push(childNode);
        }

        return currentNode;
    }

    function getEntityAttributes(entityId) {
        if (!entityAttributes$.has(entityId)) {
            var observable = attributeService
                .getEntityAttributes(entityId, 'SERVER_SCOPE', [
                    'SPACE-NAME',
                    'SPACE-PICTURE',
                    'SPACE-TYPE',
                    'FLOOR-NAME',
                    '_INSTALLATION_TYPE',
                    'ALRM_SEVERITY',
                ]).pipe(
                    self.ctx.rxjs.map(
                    attributesArray => {
                        return attributesArray
                            .reduce((acc,
                                current) => {
                                    acc[current.key] = current.value;
                                    return acc;
                                }, {});
                    })
                );
            // Assuming the service returns an observable, we want to cache it.
            entityAttributes$.set(entityId, observable);
        }
        return entityAttributes$.get(entityId);

        //return attributeService.getEntityAttributes(entityId, 'SERVER_SCOPE', ['SPACE_NAME', 'SPACE_PICTURE', 'SPACE_TYPE', 'FLOOR_NAME']);
    }

    function onFloorChange(floor) {
        console.log('onFloorChange', floor);

        let selectedFloorId = null;
        let params = self.ctx.stateController
            .getStateParams();

        if (floor != null) {
            selectedFloorId = floor.id;
            params['selectedFloor'] = {
                entityId: selectedFloorId,
                entityName: "selectedFloor",
                // entityLabel: "selectedFloor"
            };
        } else {
            delete params['selectedFloor'];
        }

        console.log('updateState(floor)', params);
        self.ctx.$scope.activeFloorId = selectedFloorId;
        self.ctx.stateController.updateState(null, params, false);
    }

    function onZoneChange($event, floor) {
        let paramsDebug = self.ctx.stateController
            .getStateParams();

        let selectedZoneId = $event.id;

        let params = self.ctx.stateController
            .getStateParams();
        params['selectedZone'] = {
            entityId: selectedZoneId,
            entityName: "selectedZone",
            // entityLabel: "selectedZone"
        };
        //params['targetEntityParamName'] = "selectedZone";
        params['selectedEntity'] = null;

        self.ctx.$scope.activeZoneId =
            selectedZoneId;
        self.ctx.stateController.updateState(null,
            params, false);
        onFloorChange(floor);
    }
}

self.onDestroy = function() {}
```