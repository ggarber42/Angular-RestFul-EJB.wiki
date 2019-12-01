## Iniciando um novo Angular App

Na **linha de comando**:

`ng new trabalho-angular`

### Importando o HttpClientModule

No arquivo `src/app/app.modules.ts`

No topo do arquivo adicione `import {HttpClientModule} from '@angular/common/http';` e no `@NgModule` adicione `HttpClientModule` no imports:

**app.module.ts**

```typescript

import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
import {HttpClientModule} from '@angular/common/http';

import { AppRoutingModule } from './app-routing.module';
import { AppComponent } from './app.component';
import { ListComponent } from './components/list/list.component';


@NgModule({
  declarations: [
    AppComponent,
    ListComponent,
  ],
  imports: [
    BrowserModule,
    AppRoutingModule,
    HttpClientModule,
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
``` 
### Criando o Service

`ng g service/async`

Em `src/app/services/async.service.ts`:

*  Importe o HttpClient `import {HttpClient} from '@angular/common/http'`
*  Na class AsyncService adicione ao constructor o HttpClient `constructor(private http:HttpClient)`
*  Ainda nessa class crie o método **read** que vai fazer a requisição a **API** 
```typescript
read():Observable<any>{
    return this.http.get<any>('http://localhost:8080/Crud/ws/v1/read');
  }
``` 
