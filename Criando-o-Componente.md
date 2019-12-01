Na **linha de comando**:

`ng generate component components/list` ou `ng g c components/list`

em `src/app/components/list/list.components.ts`:

* Importe o AsyncService `import {AsyncService} from '../../services/async.service'`

* Adicione ele ao constructor `constructor(private async:AsyncService)`

* Crie um vetor vazio chamado **elements** `elements = [];`

* No **ngOnInit** chame o método `read()` definido no **asynce.service.ts** e adicione os elementos obtidos na requisição **GET** ao array **elements**:

```typescript
  ngOnInit() {
    this.async.read().subscribe(el =>{
      const element = JSON.stringify(el);
      this.elements.push(element);
    });
  }

}

```

**list.components.ts**
```typescript

import { Component, OnInit } from '@angular/core';
import {AsyncService} from '../../services/async.service'

@Component({
  selector: 'app-list',
  templateUrl: './list.component.html',
  styleUrls: ['./list.component.sass']
})
export class ListComponent implements OnInit {

  constructor(private async:AsyncService) { }

  elements = [];

  ngOnInit() {
    this.async.read().subscribe(el =>{
      const element = JSON.stringify(el);
      this.elements.push(element);
    });
  }

}
```
O `src/app/components/list/list.component.html` deverá ter a seguinte codificação:

**list.component.html**

```typescript

<span *ngFor="let element of elements">{{ element }}</span>

```
e em `src/app/app.component.html`:

**app.component.html**

```
<div>
    <app-list></app-list>
</div>

```