# Postorder Traversal Iterative

```
def postorderIterative(root):
    stackNode = []
    dataNode = []
    
    stackNode.append(root)
    while len(stackNode) > 0:
        recent = stackNode[-1]
        
        stackNode.pop()
        dataNode.append(recent.val)
        
        if recent.left:
            stackNode.append(recent.left)
            
        if recent.right:
            stackNode.append(recent.right)
            
    while len(dataNode) > 0:
        print(dataNode.pop(), end = ", ")
        
```

# Preorder Traversal Iterative

```
def preorderRecursive(root):
    stack = []
    
    stack.append(root)
    while len(stack) > 0:
        recent = stack[-1]
        stack.pop()
        
        print(recent.val, end = ", ")
        
        if recent.right:
            stack.append(recent.right)
            
        if recent.left:
            stack.append(recent.left)
```