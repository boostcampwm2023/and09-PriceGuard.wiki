![image](https://github.com/boostcampwm2023/and09-PriceGuard/assets/37584805/707e7ab8-3c93-44be-98c3-03a17494f6ac)

```xml
    <action
        android:id="@+id/action_global_listFragment"
        app:destination="@id/productListFragment"
        app:popUpTo="@id/productListFragment"
        app:popUpToInclusive="true" />
    <action
        android:id="@+id/action_global_recommendFragment"
        app:destination="@id/recommendedProductFragment"
        app:popUpTo="@id/recommendedProductFragment"
        app:popUpToInclusive="true" />
    <action
        android:id="@+id/action_global_myPageFragment"
        app:destination="@id/myPageFragment"
        app:popUpTo="@id/myPageFragment"
        app:popUpToInclusive="true" />
```



context

![image](https://github.com/boostcampwm2023/and09-PriceGuard/assets/37584805/34d1a722-af07-44c0-915a-e3ec27ace19e)

```kotlin
return when (response) {
            is APIResult.Success -> {
                RepositoryResult.Success(
                    response.data.trackingList?.map { dto ->
                        ProductData(
                            dto.productName ?: "",
                            dto.productCode ?: "",
                            dto.shop ?: "",
                            dto.imageUrl ?: "",
                            dto.targetPrice ?: 0,
                            dto.price ?: 0,
                            GraphDataConverter().toDataset(dto.priceData)
                        )
                    } ?: listOf()
                )
            }

            is APIResult.Error -> {
                handleError(response.code, isRenewed) {
                    getProductList(true)
                }
            }
        }
```

![image](https://github.com/boostcampwm2023/and09-PriceGuard/assets/37584805/6c948e07-69fb-4667-8dca-c751737dbb5c)

