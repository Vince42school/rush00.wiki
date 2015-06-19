## DB 

USER
{
* int id;
* str password;
* str login;
* bool admin;
}

BASKET
{
* int id;
* int id_user;
* int id_article;
* int quantity;
}

ARTICLE
{
* int id;
* str name;
* int price;
* int category;
* int quantity;
}

CATEGORY
{
* int id;
* str name;
}