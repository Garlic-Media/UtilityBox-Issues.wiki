## Adding a product
1. To add a single product, simply press the "Create New"-button.
2. Input your article number and press "Okay".
3. Another prompt will ask for the product name (this is your name for the product) and supplier article number. Press "Okay" when done.
4. The program will immediately push the new product to the database and then display in the window where you can make further changes.

## Adding a package
> A package acts like a product but is technically a group. Ex: Say you have a hoodie and sweat pants, they are separate products but you want to sell them as a package. You can then add a package that contains those products. The package then has independent pricing and information.
1. Press the "Create New"-button.
2. Input your package number and press "Okay".
3. A prompt will show up and ask you to add the package name (this is your name for the package) and all the included products. Simple input each article number into the list. Once done, press "Okay".
4. The program will immediately push the new package to the database and then display in the window where you can make further changes.

## Importing products
1. To import products from an Excel-file. Simply go to "File" > "Import" > "Products".
2. A file selector window will open. Find and select your excel file.
3. To match the data to the columns a window will pop up where you can select which column has an article number/name/supplier article number and so on. 
    - Do take into consideration that omitting name or supplier article number will prevent the product from being added. Article number must always be present. 
    - The import will always use the information present in the file. So for example, if you want to simply update product data from an excel but not change the name of existing products. Ignore the name field, the program will match articles based on the article number and update all the other information that's not ignored.
4. Once done press "Import". A progress window will pop up and the application will be "locked" until completed or aborted.
    > If the product list doesn't update with the new products, try refreshing by pressing the refresh button next to the search bar.