mappedBy="customer"
说明在两个关联的实体Bean中,orders这一端是关系的拥有者,

##Orders一方的表中生成到关联类的外键

且mappedBy只有在双向关联时,才会使用这个属性cascade=ALL

##当Orders做CRUD操作时,Customer都会进行相应操作


@joincloumn防止生成中间表

只有一方维护关系即可
