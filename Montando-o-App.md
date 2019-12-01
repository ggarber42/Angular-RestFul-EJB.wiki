## Iniciando um novo Angular App

Na **linha de comando**:

`ng new trabalho-angular`

### Importando o HttpClientModule

No topo do arquivo adicione `import {HttpClientModule} from '@angular/common/http';` e no `@NgModule` adicione `HttpClientModule` no imports:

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

