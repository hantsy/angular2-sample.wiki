#Display post list and post details

Let's create a few components to implement a simple master details view.

* The master view display a list of posts
* When click the link of the every post, go to the details view to display the selected post info.
* In the details view, it is possible to go back to the master view through a link.


## Generate new posts component

Open a terminal, switch to the project root folder, and use Angular CLI to generate new components

	ng g component posts

You will see the following info.

	create src\app\posts\posts.component.css
	create src\app\posts\posts.component.html
	create src\app\posts\posts.component.spec.ts
	create src\app\posts\posts.component.ts 
	create src\app\posts\index.ts           
	create src\app\posts\shared\index.ts    
	

By default, the newly created compoennts will be generated into a new folder *posts* under *src\app* folder.

**posts.component.ts** declares a component named `PostsComponent`.

Open the **posts.component.ts** file.

	@Component({
	  moduleId: module.id,
	  selector: 'app-posts',
	  templateUrl: 'posts.component.html',
	  styleUrls: ['posts.component.css']
	})
	export class PostsComponent implements OnInit {
		//...
	}

**posts.component.css** is a CSS style file used for `PostsComponent`, **posts.component.html** is the template file for `PostsComponent`. 

**posts.component.spec.ts** is the unit test.


	import { By }           from '@angular/platform-browser';
	import { DebugElement } from '@angular/core';

	import {
	  beforeEach, beforeEachProviders,
	  describe, xdescribe,
	  expect, it, xit,
	  async, inject
	} from '@angular/core/testing';

	import { PostsComponent } from './posts.component';

	describe('Component: Posts', () => {
	  it('should create an instance', () => {
		let component = new PostsComponent();
		expect(component).toBeTruthy();
	  });
	});

**index.ts**(in *src\app*) exposes the `PostsComponent` as module.

	export * from './posts.component';

**shared\index.ts** is an empty file now, it is a placeholder to expose the common classes in the *shared* folder. 

## Display post list

By default when you run this project, it displays the content of `AppComponent`, it is the root component of other components.

Open the *src\index.html*.

	<body>
		<app-root>Loading...</app-root>
		//...
	</body>	

**app-root** is the selector of `AppComponent`.

*src\app.component.html* is the base template of this application. Now what we want is when users navigate the home page(http://localhost:4200), display the Post list.

This navigation work can be done through the new angular router.

Add the newest angular router in the *pakcage.json* file.

    "dependencies": {
		//...
		"@angular/router": "3.0.0-alpha.7",
	}

Then update the dependencies.

	npm update	
	
**NOTE**: Angular RC1 deprecated the router in the beta stage, and introduced a new router. In RC2, the router was redigned again, the new router version jumps to 3.0.0.	

Create a file in *src\app\*, named **app.routes.ts**.

	import { PostsComponent} from './posts/';

	export const AppRoutes = [
		  { path: '', component: PostsComponent }
	];
	
Open the *src\app.component.html*.

Add the **router-outlet**.

	<h1>
	  {{title}}
	</h1>
	<router-outlet></router-outlet>	
	
Run the application, you will see the following screen.

![Router works](https://github.com/hantsy/angular2-sample/wiki/router-works.png)

Let's add some Post data and display them.

Open *src\app\posts\posts.compoennts.ts* file.

	export class PostsComponent implements OnInit {

	  posts: Post[];

	  constructor() { }

	  ngOnInit() {
		this.posts = [
		  { id: 1, title: 'Fist Post ', content: 'Content of First Post' },
		  { id: 2, title: 'Second Post ', content: 'Content of Second Post' },
		  { id: 3, title: 'Third Post ', content: 'Content of Third Post' }
		];
	  }

	}

Creat a new file *src\app\posts\shared\post.model.ts*, it is a model class wrap the Post fields.	

	export class Post {
	  id: number;
	  title: string;
	  content: string;
	}

Add `import` in *src\app\posts\posts.compoennts.ts*.

	import {Post} from './shared/post.model';
	
Open  *src\app\posts\posts.compoennts.html*.

	<p>
		posts works!
	</p>
	<ul>
		<li *ngFor="let post of posts">
			{{post.id}} {{post.title}}, {{post.content}}
		</li>
	</ul>

Save all files, the home page is refreshed, you will see the following screen.	
	
![Posts works](https://github.com/hantsy/angular2-sample/wiki/posts-works.png)

Next, we will try to implement the master-detail pattern, click the link in post list(master view), and pass an **Id** as parameter, and go to post details view, and display the details of the Post.

##Display post details

Enter the *src\app\posts* folder.

Create a new compoent named `PostDetailsComponent`.
	
	ng g component --flat PostDetails
 
**--flat** tells **ng** command to skip creating the component folder and generate files in the current folder.

To share the data between master view and details view, create a `PostService`. 

    ng g service Post   										 

I will generate two files under *src* folder, *post.service.ts* and test file *post.service.spec.ts*.

	import { Injectable } from '@angular/core';
	import {Post} from './posts/shared/post.model';

	@Injectable()
	export class PostService {
	  posts: Post[] = [
		{ id: 1, title: 'Fist Post ', content: 'Content of First Post' },
		{ id: 2, title: 'Second Post ', content: 'Content of Second Post' },
		{ id: 3, title: 'Third Post ', content: 'Content of Third Post' }
	  ];

	  constructor() { }

	  getPosts(): Post[] {
		return this.posts;
	  }

	  getPost(id: number):Post {
		return this.posts.find(post => post.id == id);
	  }

	}
	
The `PostService` is Angular service and annotated with `@Injectable()`. Add two methods to get all posts and get post by id. 

**NOTE**: in the real project, the posts should be retrieved from REST APIs. We will implement them later in the further posts.

Open the *src\app\posts\posts.compoent.ts* file, add some modification.

	//...
	import {ROUTER_DIRECTIVES} from '@angular/router';
	import {PostService} from '../post.service';

	@Component({
	  //...
	  directives: [ROUTER_DIRECTIVES],
	  providers:[PostService]
	})
	export class PostsComponent implements OnInit {

	  posts: Post[];

	  constructor( public postService:PostService) { }

	  ngOnInit() {
		this.posts = this.postService.getPosts();
	  }

	}

Inject `PostService` into `PostsComponent` via constructor arguments, do not forget declare **providers** in `@Component` annotation. We also declare  **directives**(`ROUTER_DIRECTIVES`) are used in this component template.

Open the *src\app\posts\posts.compoent.html* file, add link to navigate to post details view.

	//...
	<a [routerLink]="['/posts', post.id, 'details']">{{post.id}}</a>, {{post.title}}, {{post.content}}
	//...

Define route rule in the `src\app\app.routes.ts` file.

	{ path: 'posts/:id/details', component: PostDetailsComponent },

Open the *src\app\posts\post-details.compoent.ts* file. Add codes to retrieve post details via the getPost method of `PostService`.

	//...
	import {ROUTER_DIRECTIVES, ActivatedRoute} from '@angular/router';
	import {PostService} from '../post.service';

	@Component({
	//...
	 directives: [ROUTER_DIRECTIVES],
	  providers:[PostService]
	})
	export class PostDetailsComponent implements OnInit {	
	  post:Post;

	  constructor(public route:ActivatedRoute, public postService:PostService) {}

	  ngOnInit() {
		this.post= this.postService.getPost(this.route.snapshot.params['id']);
	  }
	}

Utilize a `ActivatedRoute` to get the parameter **id**, and retrieve a single Post via the parameter id. Same as `PostsComponent`, declare providers and directives used in this component.

Open the *src\app\posts\post-details.compoent.html* template, add a link to go back to post list view, and display the data.

	<a [routerLink]="['/']">Post list</a>
	<div>{{post.id}}</div>
	<div>{{post.title}}</div>
	<div>{{post.content}}</div>	
	
Save all files, after the browser is refreshed. 

In the post list view, click the link on the **id** field, it will navigate to post details view, as the following screen.

![Details works](https://github.com/hantsy/angular2-sample/wiki/details-works.png)	

##Common layout

In the post details view, there is a link to go back to post list view. We can move it to common navigation bar and share it between different components.

Generally, a page layout could be consist of header, sidebar, content body, and footer section, and only content section are replaced with different content in different views.

In this sample, we will create a simple header and footer components to demonstrate the page layout.

Modify the `AppComponent` template file *app.component.html*, and act as the common layout for all chidren components.

	<app-header>
	</app-header>
	<h1>
	  {{title}}
	</h1>
	<router-outlet></router-outlet>
	<app-footer>
	</app-footer>
	
Create a `HeaderComponent` and `FooterComponent` in the *src\app\shared*.	

The content of the *header.component.ts*.
	
	import { Component } from '@angular/core';
	import { ROUTER_DIRECTIVES } from '@angular/router';

	@Component({
	  moduleId: module.id,
	  selector: 'app-header',
	  templateUrl: 'header.component.html',
	  directives: [ROUTER_DIRECTIVES]
	})
	export class HeaderComponent {
	}

The content of the *header.component.html*.
	
	<ul>
		<li><a [routerLink]="['/']">Post List</a></li>
	</ul>

The content of *footer.component.ts*, unlike other component, in `FooterComponent`, use a inline template string.

import { Component } from '@angular/core';
import { ROUTER_DIRECTIVES } from '@angular/router';

	@Component({
	  moduleId: module.id,
	  selector: 'app-footer',
	  template: '<hr><div>{{copyright}}</div>'
	})
	export class FooterComponent {
	  copyright = 'Copyright 2016 @ Hantsy';
	}
	
Run the application again, you will see the following screen in the post details view.

![Common layout](https://github.com/hantsy/angular2-sample/wiki/common-layout.png)		

Click the **Post list** link at the top of this page, it will be back to the post list.

##Summary

In this post, we created some compoennts, and create a common layout for the chidren compoennts. Also experienced the new Angular Router and used it to navigate between master view(`PostsComponent`) and details view(`PostDetailsComponent`).
