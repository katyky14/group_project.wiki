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
        // When on a single product, use the product slice.
        product: {
            [reviewId]: {
                ...reviewData,
                User: {
                    ...userData
                },
                reviewImages: [imagesData]
        },
        // When on the user's reviews, use the user slice.
        user: {
            [reviewId]: {
                ...reviewData,
                User: {
                    ...userData
                },
                product: {
                    ...productData
                },
                reviewImages: [imagesData]
        }
    },
    shoppingCart: {
        productBasket: {
            [productId]: {
                ...productData,
                quantity
            },
        }
    }
}
```