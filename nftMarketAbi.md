# nftMarketAbi
* cancelMarketSale(marketTokenId): Cancels the sale of the token in the market with the given ID.
* createCollection(collectionName, collectionSymbol, collectionImage, description, categories): Creates a new NFT collection with the specified parameters.
* createMarketSale(tokenId): Creates a market sale for the token with the given ID.
* createMarketToken(collectionAddress, tokenId, price): Creates a market token for the specified NFT with the given collection address, token ID, and price.
* createToken(collectionAddress, tokenUri): Creates a new token in the specified collection with the given token URI.
* createUser(name, emailAddress, pictureUri): Creates a new user with the specified name, email address, and picture URI.
* deposit(): Deposits funds to the contract.
* setCategories(categories, f_pictures, b_pictures): Sets the categories, front pictures, and back pictures for the collections.
* setListingPrice(x): Sets the listing price for the market.
* updateUserEmail(emailAddress): Updates the email address of the calling user.
* updateUserName(name): Updates the name of the calling user.
* updateUserPicture(pictureUri): Updates the picture URI of the calling user.
* fetchAllMarketItems(): Returns an array of all the market items, including their details.
* findCollection(owner_, collectionName): Checks if a collection exists for the given owner and collection name.
* getAllCollections(): Returns an array of all collections with their details.
* getAllCollectionsAddresses(): Returns an array of all collection addresses.
* getCategories(): Returns an array of all the categories.
* getCategoryByName(catName): Returns the name, front picture URI, and back picture URI of the category with the given name.
* getCollectionCount(): Returns the number of collections.
* getCollectionNftCount(collectionId): Returns the number of NFTs in the collection with the given ID.
* getMarketItemCount(): Returns the number of market items.
* getMyCollections(owner_): Returns an array of collections owned by the specified owner.
* getUser(user): Returns the details of the user with the specified address.
* getUserLikedCollections(user): Returns the number of collections liked by the user with the specified address.
* getUserLikedNFTs(user): Returns the number of NFTs liked by the user with the specified address.
* inCollectionArray(_address): Checks if the specified address is present in the collection array.
* listingPrice(): Returns the listing price for the market.
* marketOwner(): Returns the owner of the market contract.