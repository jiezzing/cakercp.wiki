# HTML/blade
* 4 space-indentation
*  **CamelCase** convention.
* As much as possible, create a partial file for related elements.
* Check detailed standard: [Framgia Coding Standards](https://github.com/framgia/coding-standards/blob/master/eng/html_css/standard.md).
***
# Laravel
### Environment
* **MUST** put sensitive information to `.env` file.
* `.env` file **MUST NOT** be commited into the repository.

### Models
* Model names **MUST** be in **SINGULAR** form with **Camel Casing **
> > Example: 
> > > Admin
> > > CorporateAdmin
* Model **MUST** be in **SINGULAR** form
> > Example: 
> > > User
> > > Activity 
* Relationship naming conventions (read more: https://webdevetc.com/blog/laravel-naming-conventions/#section_relationships)
> > - **hasOne or belongsTo relationship (one to many)**
> > > - should be in singular form
> > > - follow the same naming conventions of normal model methods 
> > > - camelCase, but with the first letter lower case
> > > > Example: 
                                public function postAuthor()
                                public function phone()
                    - hasMany, belongsToMany, hasManyThrough (one to many)
                        - the same as the one to many naming conventions, however, it should be in plural.
                            Example:
                                public function comments()
                                public function roles()
                - Model properties MUST be in snake_case
                    Example: $user->created_at
                - Model methods MUST be in camelCase, but with the first letter lower case
                    Example: public function sampleFunction()
* Model names **MUST** be in singular form with TitleCase (First letter is in uppercase).
* Models must be **Singular**. Example: `User` and `Activity`.
* `hasOne` or `belongsTo` relationship methods **MUST** be in singular form, example: `public function phones()`.
* Any other relationships other than `hasOne` or `belongsTo` **MUST** be in plural form, example: `public function comments()`.
* Model properties should be in **snake_case**, example: `$user->created_at`.
* Model methods should be in **camelCase**, example: `public function scopePopular($query)`.


### Controllers
* Controller names **MUST** start with a noun(in **PLURAL** form), then followed by the word `Controller` Example: `UsersController` and `ActivitiesController`
* Must be placed inside the `API` Directory. Example `API/UsersController`

### Variables
* General rule for variable is it **SHOULD** be in **camelCase**. Example: `$articlesWithAuthor`
* Collection names **SHOULD** be descriptive and in **PLURAL** form. Example: `$activeUsers = User::active()->get()`
* Single Object **SHOULD** be descriptive and in singular form. Example: `$activeUser = User::Active()->first()`
* Array indexes should also be in **snake_case**, example: `$request['first_name']`

### Views
* You **MUST NOT** make non UI-related operations inside blade templates.

### Database
* Table names **MUST** be in plural form and **MUST** be all **lower-case**
* Table column names **SHOULD** be in **snake_case** without the model name
* Foreign keys MUST be singular model name with _id suffix. Example: `user_id`
* Changes to the Database **MUST** be in a **NEW** and **separate** migration file.

***
# Vue.js
Official Style Guide is found here: [Vue.js Style Guide](https://vuejs.org/v2/style-guide/)
### Components
* Component names must be in **snakeCase**.
* **Filenames** of components **MUST** be in **TitleCase**. Example: `Component.vue`
* Component `data` **MUST** be a function.

### Props
* Prop definitions **SHOULD** be as detailed as possible. Good: `props: {status: String}`, Bad: `props:['status
]`.

### Directives
* `v-for` **MUST** always use a `key`. Example: `<li v-for="todo in todos" :key="todo.id">`.
* Avoid using `v-if` on the same element as `v-for`. When used in filtering, use `computed`. When used in rendering, move the `v-if` to a container element like `ul` or `ol`

### Routes
* Component routes **SHOULD** be placed in the `routes.js` file.

***

# CSS/SCSS
* 2-space-indentation
* When naming element classes and ids, we will use  **hyphen-separated**  names.
* Use single quotes `''` for path names. Example :  `@import 'bootstrap'`
* Never use internal and inline styles.
* Don't use one-line block styles.
* It's a good practice to order your attributes in an alphabetical way.

# PHP
* Please refer following: [PSR-2 Coding Style](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-2-coding-style-guide.md)

# Overall
* Avoid trailing spaces
* Avoid double spacing, unless you need to put tabs to align
* Always put space after comma `(,)`
* When commenting, Leave a space before the Actual comment, and Capitalize the First Letter. E.g: `// This is a comment`
* Always put the opening braces in the next line
```
public function index()
{
  //foo bar
}
```

# Standards and Rules
```
File Structure:
js
  Admin
  Corporate
  CorporateStudent
  Normal
    views
      index.vue
      packages.vue
      courses.vue
    components
    store

  Base
    navBar.vue
    form.vue

Test
  Unit
    Admin
    Corporate
    CorporateStudent
    Normal
      RegisterNormalTest
      DisplayNormalTest


Rules:
Filename should be camelCase
Partial styles should be  prefixed with '_'
Class styles should be seperated by '-'
Avoid !important as much as possible unless NO CHOICE
New sass file requires min of 5 classes / id / element
```