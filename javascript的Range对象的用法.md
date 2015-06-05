setStart(node,offset)/setEnd(node,offset)方法

当node是文本节点时，offset是文本节点的字符偏移(0开始计数，包含边界)，range对象的startContainer属性的值是node文本节点。

当node是元素节点是，offset是node节点的父节点的childNodes中的第offset个子节点，range对象的startContainer属性的值是node的父节点(元素节点)。

开始节点与结束节点不能错位，不然选range对象为空对象。

setStartBefore(node),setStartAfter(node)/setEndBefore(node),setEndAfter(node)

开始节点与结束节点不能错位，要不然选取的range将是空对象。