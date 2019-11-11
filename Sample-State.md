## Sample State 
```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'yeastasian',
      }
      2: {
        id: 2,
        username: 'Spudd86'
      }
    }
    comments: {
      40: {
        id: 40,
        user_id: 1,
        post_id: 4
      }
      41: {
        id: 41,
        user_id: 2,
        post_id: 4
      }
    }
    posts: {
      1: {
        id: 1,
        title: 'The Best Apple Cider Doughnuts Recipe'
        body: 'While apple cider doughnuts are often made with a cake-like batter...',
        author_id: 30
      }
    }
    authors: {
      1: {
        id: 1,
        name: 'Stella Parks'
      }
    }
    tags: {
      1: {
        id: 1,
        tag: 'cider'
      }
      2: {
        id: 2,
        tag: 'donuts'
      }
      3: {
        id: 3,
        tag: 'refined coconut oil'
      }
    }
  }
  errors: {
    login: ['Invalid credentials'],
    AddCommentForm: ['Body can't be blank']
  }
  session: { currentUser: 2 }
}
```