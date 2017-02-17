# Avant de commencer

Télécharger la release du chapitre précédent [ici](http://vps351058.ovh.net/livecoding/ng2-chapitre1-correction/repository/archive.zip?ref=releasev0.1), puis décompresser le.

Ensuite, on initialise git via la commande `git init`

Puis on créer une nouvelle branche.

# Forms validation
## Template driven

## Model driven

```javascript
// src/app/app.module.ts
...
import { ReactiveFormsModule } from '@angular/forms';
...

imports: [
    ...
    ReactiveFormsModule
],
providers: [],
bootstrap: [TodoComponent]
...
```

```javascript
// src/app/todo/todo.component.ts
  export class Todo {
    id:number;
    title:string = '';
    complete:boolean = false;
    author:string = '';
  }
```

```javascript
// src/app/todo/todo.component.ts
import { FormGroup, FormBuilder, Validators } from '@angular/forms';

newTodo = new Todo();
active:boolean = true;

submitted:boolean = false;
todoForm: FormGroup;

formErrors = {
  'title': '',
  'author': ''
};

validationMessages = {
  'title': {
    'required': 'Title is required.',
  },
  'author': {
    'required': 'Author is required.'
  }
};

constructor( private todoDataService: TodoDataService, private fb: FormBuilder ) { }

ngOnInit(): void {
  this.buildForm();
}

onSubmit() {
  this.submitted = true;
  this.newTodo = this.todoForm.value;
  if(this.todoForm.valid){
    this.addTodo();
    this.submitted = false;
  }
}

buildForm(): void{
    this.todoForm = this.fb.group({
      'title' :  ['', Validators.required],
      'author' : ['', Validators.required]
    });

    this.todoForm.valueChanges.subscribe(data => this.onValueChanged(data));

    this.onValueChanged();
  }

  onValueChanged(data?: any){
    if(!this.todoForm) { return;}
    const form = this.todoForm;
    for (const field in this.formErrors){
      this.formErrors[field] = '';
      const control = form.get(field);
      if(control && control.dirty && !control.valid){
        const messages = this.validationMessages[field];
        for (const key in control.errors){
          this.formErrors[field] += messages[key] + ' ';
        }
      }
    }
  }

  addTodo() {
    this.active = false;
    this.todoDataService.addTodo(this.newTodo);
    this.newTodo = new Todo();
    this.buildForm();
    setTimeout(() => this.active = true, 0);
  }

```

``` javascript
<form [formGroup]="todoForm" (ngSubmit)="onSubmit()">
 <md-input-container [dividerColor]="(todoForm.controls.title.errors && todoForm.controls.title.touched) ? 'accent' : null" class='full-width'>
   <input md-input type="text" placeholder="Que voulez-vous faire ?"
         id="title" class="form-control" formControlName="title">
   <md-hint *ngIf="todoForm.controls.title.errors && todoForm.controls.title.touched" align="start" >
     {{ formErrors.title }}
   </md-hint>
 </md-input-container>
 <md-input-container [dividerColor]="(todoForm.controls.author.errors && todoForm.controls.author.touched) ? 'accent' : null" class='full-width'>
   <input md-input type="text" placeholder="Qui êtes-vous ?"
          id="author" class="form-control" formControlName="author" />
   <md-hint align="start" *ngIf="todoForm.controls.author.errors && todoForm.controls.author.touched">
     {{formErrors.author}}
   </md-hint>
 </md-input-container>
 <button md-button color="primary" type="submit" [disabled]="!todoForm.valid" name="button">Ajouter</button>
</form>

```
# Data
## LocalStorage

Afin de sauvegarder nos données, nous allons utiliser le [localStorage](https://developer.mozilla.org/en/docs/Web/API/Window/localStorage)

`npm install --save angular2-cool-storage`


```javascript
// app.module.ts
...
import { CoolStorageModule } from 'angular2-cool-storage';

@NgModule({
  ...
  imports: [
    BrowserModule,
    FormsModule,
    HttpModule,
    CoolStorageModule
  ],
  ...
})
export class AppModule { }
```
```javascript
// todo.service.ts
...
import { CoolLocalStorage } from 'angular2-cool-storage';

localStorage: CoolLocalStorage;
private storageKey:string = "UserStorage";

constructor(localStorage: CoolLocalStorage ) {
      this.localStorage = localStorage;
      this.populateTodo();
}

populateTodo(){
    if(this.localStorage.getObject(this.storageKey)){
      this.todos = this.localStorage.getObject(this.storageKey)
    }
}

saveTodo(){
  this.localStorage.setObject(this.storageKey, this.todos);
}
addTodo(todo: Todo): TodoDataService {
	if (!todo.id) {
		todo.id = ++this.lastId
	}
	this.todos.push(todo);
  this.localStorage.setObject(this.storageKey, this.todos);
	return this;
}
...
```

## API RESTFul (Http)
``` javascript
//src/app/app.module.ts
...
import { ReactiveFormsModule } from '@angular/forms';
...
imports: [
   BrowserModule,
   FormsModule,
   MaterialModule.forRoot(),
   HttpModule
   HttpModule,
   ReactiveFormsModule
 ],
...

```

```javascript
// src/app/todo/todo-data.service.ts

import { Http, Response, Headers } from '@angular/http';
import 'rxjs/add/operator/map';
...

private apiURL = 'http://localhost:1337/todo';

constructor(private http: Http) { }

addTodo(todo: Todo) {
    let headers:Headers = new Headers();
        headers.append('Content-type', 'application/json; charset=UTF-8; application/x-www-form-urlencoded;');

    return this.http.post(this.apiURL, JSON.stringify(todo), {
      headers: headers
    }).map((response: Response) => response.json())
}

deleteTodoById(id: number) {
  return this.http.delete(this.apiURL+'/'+id)
          .map((response:Response) => response.json());
}

updateTodoById(id: number, values: Object = {}) {
  let headers:Headers = new Headers();
      headers.append('Content-type', 'application/json; charset=UTF-8; application/x-www-form-urlencoded;');

  return this.http.put(this.apiURL + '/' + id, JSON.stringify(values), {
    headers: headers
  }).map((response: Response) => response.json());
}

toogleTodoComplete(todo) {
 todo.complete = !todo.complete;
 return this.updateTodoById(todo.id, todo);
}

getTodos() {
  return this.http.get(this.apiURL).map(res => res.json());
}
```


```javascript

  todos:Todo[] = [];

  constructor( todoDataService: TodoDataService, fb: FormBuilder ) {
   this.todoDataService = todoDataService;
   this.fb = fb;
   this.populateTodos();
 }

 populateTodos(){
  this.todoDataService.getTodos()
    .subscribe(
      res => {
        for(let i in res){
          const todo = res[i];
          this.todos.push(<Todo>todo);
        }
      },
      err => {
        console.log(err);
      }
    )
}

addTodo() {
   this.todoDataService.addTodo(<Todo>this.todoForm.value).subscribe(
     data => {
       this.todos.push(<Todo>data);
     },
     error => {
       console.log(error);
     }
   )
   this.buildForm()
 }

deleteTodo(todo: Todo){
  this.todoDataService.deleteTodoById(todo.id)
  .subscribe(
    data => {
      this.todos = this.todos.filter(res => res.id !== todo.id);
    },
    error => {
      console.log(error);
    }
  )
}

toggleTodoComplete(todo:Todo){
  this.todoDataService.toogleTodoComplete(todo).subscribe(
    data => {
      console.log(data);
    },
    error => {
      console.log(error);
    }
  )
}
```

# Route
