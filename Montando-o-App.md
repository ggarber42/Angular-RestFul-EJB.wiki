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
*  Ainda nessa class crie o método **read** do tipo **Observable** que vai fazer a requisição a **API**, a url 'http://localhost:8080/Crud/ws/v1/read' aparece no arquivo [Service.js](https://github.com/ggarber42/Angular-RestFul-EJB/wiki/Informa%C3%A7%C3%B5es-sobre-o-EJB)

```typescript
read():Observable<any>{
    return this.http.get<any>('http://localhost:8080/Crud/ws/v1/read');
  }
``` 
**async.service.ts**

```typescript
import { Injectable } from '@angular/core';
import {HttpClient} from '@angular/common/http'
import { Observable } from 'rxjs';


@Injectable({
  providedIn: 'root'
})
export class AsyncService {

  constructor(private http:HttpClient) { }

  read():Observable<any>{
    return this.http.get<any>('http://localhost:8080/Crud/ws/v1/read');
  }
}
```

