```javascript
{
  entities: {
    users: {
      2: {
        id: 1,
        name: "user123",
        email: "user@example.com"
      },
      77: {
        id: 2,
        name: "user456",
        email: "user@example.com"
      }
    },
    reviews: {
      101: {
        id: 1,
        userId: 2,
        productId: 1,
        rating: 5,
        title: "Great product!",
        content: "5 stars!"
      }
    },
    products: {
      1: {
        id: 1,
        name: "Product 2",
        price: 5.99,
        description: "info about product"
      },
      2: {
        id: 2,
        name: "Product 1",
        price: 49.99,
        description: "info about product"
      }
    },
    cart: {
      1: {
        id: 1,
        userId: 2,
      }
    },
    cartItems: {
      1: {
        id: 1,
        cartId: 2,
        productId: 1,
        quantity: 3,
      }
    }
  },
  errors: {
    signupForm: ["Email/Password can't be blank"],
    loginForm: ["Incorrect username/password"]
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  session: { currentUserId: 2 }
}
```