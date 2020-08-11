This [example](../blob/master/Examples/Working%20with%20attachments.groovy) shows how to:

1. How to get all attachments from an object:

```groovy

ArrayList<SimplifiedAttachmentBean>sourceAttachmentBeans = im.getAllObjectAttachmentBeans(sourceObjectKey)

```

2. Filter out a specific one based on name:

```groovy

sourceAttachmentBeans = sourceAttachmentBeans.findAll{it.originalFileName == fileName}

```

3. Attaching the file to another object
```groovy

SimplifiedAttachmentBean newSimplifiedAttachmentBean = im.addObjectAttachment(destinationObjectKey, file, fileName, "Moved from object:" + sourceObjectKey, true)

```

4. Deleting the attachment from the original object
```groovy

im.deleteObjectAttachment(beanToBeMoved)

```


See the complete code [here](../blob/master/Examples/Working%20with%20attachments.groovy)