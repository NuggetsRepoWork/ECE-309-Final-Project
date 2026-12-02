# Final Project Design Log

**Author:** Christopher Cornejo · **P2 code used:** my own · **P3 code used:** my own. Code was not edited from P3 results
**Tools used:** I used Claude to help understand scope, fix syntax errors and improve the styling of the code to be neat and not sloppy, basic debugging, and to explain concepts better to me when W3 Schools and class zybooks failed. Linux was used in order to test the code to ensure it meet requirements. W3 Schools was also used in order to help with concepts as I learned syntax and coding methods.

## 1. LRU cache: why get and put are O(1)

The cache is an unordered_map from a key to a Node* and a doubly linked list. head_ is the most recent node and tail_ is the least used one.

For a get() hit on a middle node X (call the node before it A and the one after it B) the pointer changes go like this. unlink(X) sets A->next = B and B->prev = A and then X->prev and X->next both get set to nullptr. After that push_front(X) sets X->prev = nullptr and X->next = head_ and then the old head_->prev = X and head_ = X. tail_ never changes since X was in the middle.

For a put() of a new key when the cache is full it works as follows: victim = tail_, then unlink(victim) sets P->next = nullptr where P is the node before the victim, then tail_ = P, and the victim's own prev and next become nullptr. Then I erase the victim's key from the map and delete the node. The new node goes through push_front (node->next = head_, head_->prev = node, head_ = node) and then map_[key] = node.

Both are O(1) because there is no loop in them. The map hands me the node pointer right away so I never walk the list, and tail_ points straight at the least recently used node so I never search for it. Every pointer change is a set number of steps no matter how big the cache is and the hash lookup is O(1) on average.

## 2. Heap and top_k

top_k keeps a min-heap that never has more than k items in it with the worst of the k sitting on top. For each of the n items I look at the top which is O(1) and if the new item is better I pop and push which costs O(log k) since the heap only has k things in it. So the worst case is n times log k. A full sort is n log n because it sorts everything even though we only want k.

Test with n = 100,000 random ints and k = 10:
top_k: 7.264 ms
std::sort: 149.725 ms

So top_k came out around 20 times faster here.

## 3. BST height

Printed heights for ids 1..1000:
inserted in order: 1000
inserted shuffled: 23

When the ids come in sequential order every new id is bigger than everything already in the tree so it always goes to the right child. The tree turns into a linked list that only goes right. So find() has to walk up to n nodes which is O(n) instead of O(log n). The shuffled one is only 23 tall. The fix is to balance the tree. An AVL tree does rotations after inserts and removes so the height stays around log n even when the ids come in order.

## 4. Three colors in DFS

White means not visited, gray means the node is on the path we are currently on, and black means its finished.A cycle is only real when DFS runs into a gray node, meaning one that's still on the current path. If I only had visited and not visited I couldn't tell a gray node from a black one so I called every repeat visit a cycle.

Small example, a diamond. a needs b and c, and both b and c need d. DFS goes a, b, d and d finishes. Then it goes to c and c sees d. A two color version says d was already visited and reports a cycle, but d is finished (black) and not on the path a -> c, so there is no cycle.

## 5. Inverted index vs. linear scan

| documents | index (ms/query) | linear (ms/query) |
| --------- | ---------------- | ----------------- |
| 100       | 0.1027           | 4.6280            |
| 1,000     | 0.2860           | 41.1020           |
| 5,000     | 0.8709           | 190.1195          |

The linear scan time goes up about the same as the number of documents. 50 times more documents made it about 41 times slower but the index only got about 8 times slower. At 5,000 docs the index is over 200 times faster. The index only looks at documents that have the query words (through the postings lists) while the linear scan re-reads every document every time.

## 6. Threat model

The default chain blocks shell tricks like `;` `|` `&` backticks `$(` `>` `<` and also `rm -rf` and `sudo`. It only lets a short list of programs run it asks the user before git, make, g++ and python3, and it stops more than 5 commands in 60 seconds. This protects against chaining commands, redirecting output, unlisted programs, and the model spamming commands. What it does not protect against is python3 being on the allowlist. python3 can run any code at all, like `python3 -c "import os; ..."` so it can delete files or read whatever it wants and g++ can compile and run anything as well. The pattern checks are just string matching and have no idea what the command does. The confirm prompt only helps if the user reads it.

## 7. What I would design differently

In BST remove, when a node has two children I copy the successor's whole record into it and then delete the successor. That works but it copies the whole record every time. I would relink the successor node itself instead, so nothing gets copied
