```js
{
    entities: {
        users: {
            1: {
                id: 1,
                email:  "kevinmalone@dundermifflinpc.com",
                firstName:  'Kevin',
                lastName:  'Malone',
                bio:  'No, its not Ashton Kutcher. Its Kevin Malone',
                birthday:  '1979-05-04',
                gender:  'male'
            }
        },
        posts: {
            1: {
                id: 1,
                userId:  1,
                content:  'Me think, why waste time say lot word, when few word do trick. When me president they see. They see'
            },
            2: {
                id: 2,
                userId: 6,
                content:  'Hello world!'
            },
            3: {
                id: 3,
                userId: 4,
                content:  "I miss myspace"
            }
        },
        friends: {
            1: {
                id:  1,
                userId:  1,
                friendId:  2, 
            },
            2: {
                id: 2,
                userId:  1,
                friendId:  6,
            }
        },
        likes: {
            1: {
                id: 1,
                userId: 1,
                postId: 2
            },
            2: {
                id: 2,
                userId: 6,
                postId: 1
            }
        },
        comments: {
            1: {
                id: 1,
                userId: 1,
                postId: 6,
                body:  "Hmm, that's an interesting perspective."
            },
            2: {
                id: 2,
                userId: 4,
                postId: 1,
                body:  "Love your post!"
            }
        }
    },
    ui: {
        modal:  true/false,
        loading: false
    },
    errors: {
        createUserError:  ['That email is already taken'],
        loginError:  ['Invalid combination of email and password ']
    },
    session: {
        currentUserId:  1
    }
}
```