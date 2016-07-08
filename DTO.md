# 标题在这里
在做项目的时候我们可能会遇到一个很严峻的问题：我们希望获得的数据和我们的实体类并不一致，有所区别。比方说我希望在前端获取到的一个关于微博的数据是这样的
```json
{
    "id":"1",
    "author":"someone",
    "iLike":"true",
    "content":"here is content",
    "whoHaveReadIt":["one","another"],
}
```
然而我们的实体类，是对于关系数据库当中的关系与表的映射，往往会长这样
```Java
public class Weibo{
    private Integer id;
    private Author author;
    private List<Like> likes;
    private String content;
    // getter and setter
}
```
显然与上面的json有所差异。那么怎么样获取在实体类中所缺失的数据呢？比方说获取我是否已经给这个微博点赞，我们可能会这样写
```Java
Weibo weibo; //get from the database
Author author; // this is me
Boolean isLike = true; // defining whether i am in the authors of the likes;
```
诚然，这是一种可行的办法，但是实际情况是，我们在搜索微博，查看我的微博，查看别人的微博，查看收藏的微博等等的一系列的操作当中，我们可能都需要获取这个数据，如果在每一个对应的操作当中都写上这一段代码，并不是一个很好的做法。于是我们引入了一个概念：Data Transfer Object，简称DTO。   
DTO是什么？DTO是另一种Model，区别于我们在使用Hibernate所写的实体类(Entity class)，它是对于具体业务逻辑或者说我们现实中所需要的数据对象的表现。相对于实体类，我们可以在DTO中自由地增加或者删除我们所需要的字段，而不受太多数据库方面的限制。

待更新