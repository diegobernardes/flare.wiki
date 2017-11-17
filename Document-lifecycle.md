Our document lifecycle works, but could be tons of times better. There is a real need to redesign how the documents are keep with Flare.  
Each repository could have your own representation, but we are going to detail better MongoDB in this document.

Every revision of a document should be kept. When a update/create request comes, the subscription should identify at what point from document revision it is and then send the new messages. On a delete, the only need is to notify the client and release the mark from subscription.  

But we can`t keep the documents forever, first, because they are just useless and because they can cause a DB slowdown. So, the repository, in this case MongoDB, should have a worker that do a vacuum on database cleaning unnecessary data.