```js
store = {
    session: {
        user: {
            id,
            username,
            email,
            firstName,
            lastName
        }
    },
    products: {
        allProducts: {
            [productId]: {
                ...productData,
            },
        },
        singleProduct: {
            ...productData,
            productImages: [imagesData],
            Owner: {
                ownerData
            }
        },
    },
    reviews: {
    }
    shoppingCart: {
    }
}
```