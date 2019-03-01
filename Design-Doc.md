This project is still work-in-progress and the underlying design is constantly evolving. This document documents the up-to-date design of the project.

The author (yuzhenmi) has no prior experience building a WYSIWYG editor. The design is heavily influenced by [prosemirror](https://github.com/prosemirror) and web browsers.


## Tokens

The persistent document state is fully defined by an array of tokens. A token can be an opening tag of an element in the document model, a closing tag, or a text character. This is similar to how browsers work, where HTML is parsed into tokens. An opening tag token can also contain additional attributes that describe the document model element.

The advantage of representing the document state as an array of tokens is that transformations can be easily described through inserts and deletions. Whereas with a tree data structure, additional operation types must be introduced to properly manipulate the tree.

When a document is initialized, tokens are constructed from the document markup through the process of tokenization. This process is performed by a tokenizer, implemented as a state machine, that traverses through the markup to build tokens while performing validation on the markup.


## Model tree

While tokens are useful for applying state transformations, they are not convenient for accessing elements in the document. In a simple document, there may be paragraph elements, and text elements within each paragraph element. To easily traverse the hierarchical structure of elements, it is more useful to describe the document as a tree, where each element is described as a node in the tree.

The process of building a model tree from an array of tokens is carried out by a model parser. As input, the model parser accepts a token array and a document (the root node of the model tree). The goal is to apply the state described by the token array to the document. This is implemented as a state machine where the model parser traverses through the tokens and applies changes to the document as needed.


## Render tree

While the model tree describes the document semantically, the render tree describes how the document should be rendered. For example, a paragraph node in the model tree is translated to a block node in the render tree. In a simple document, the render tree should have the identical structure as its model tree counterpart. The advantage of separating the render tree from the model tree is that it enables additional players to contribute to the render tree. For example, a plugin may modify the render tree without modifying the model tree.


## Layout

The render tree describes how a document should be rendered, but it does not have the context of a physical canvas. A physical canvas has dimensional constraints, to take a render tree and put it on a physical canvas, the process of layout has to be applied on the render tree to resolve to positional information.

The layout process breaks down the render tree into a tree of various types of boxes: document box, page box, line box, and inline box. Each of these boxes maintains its own positional information so that the physical dimensions of the document are known.


## View

The layout tree describes the physical dimensions of the document, but the document is still not displayed on the device. A view tree gets constructed from the layout tree and displays the document on the device.