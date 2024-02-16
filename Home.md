<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Search and Highlight within iframe</title>
<style>
.highlight {
    background-color: yellow;
}
</style>
</head>
<body>

<iframe id="myIframe" src="https://example.com"></iframe>

<script>
function highlightTextWithinIframe(iframeId, searchText) {
    var iframe = document.getElementById(iframeId);
    var iframeContent = iframe.contentDocument || iframe.contentWindow.document;
    
    var textNodes = getTextNodes(iframeContent.body);
    
    textNodes.forEach(function(node) {
        var text = node.nodeValue;
        var searchTextIndex = text.indexOf(searchText);
        
        if (searchTextIndex !== -1) {
            var parentElement = node.parentElement;
            var textBefore = text.substring(0, searchTextIndex);
            var textAfter = text.substring(searchTextIndex + searchText.length);
            
            var span = document.createElement('span');
            span.textContent = searchText;
            span.className = 'highlight';
            
            var textBeforeNode = document.createTextNode(textBefore);
            var textAfterNode = document.createTextNode(textAfter);
            
            parentElement.replaceChild(textAfterNode, node);
            parentElement.insertBefore(span, textAfterNode);
            parentElement.insertBefore(textBeforeNode, span);
        }
    });
}

function getTextNodes(node) {
    var nodes = [];
    
    function getTextNodesRecursively(node) {
        if (node.nodeType === Node.TEXT_NODE) {
            nodes.push(node);
        } else if (node.nodeType === Node.ELEMENT_NODE) {
            for (var i = 0; i < node.childNodes.length; i++) {
                getTextNodesRecursively(node.childNodes[i]);
            }
        }
    }
    
    getTextNodesRecursively(node);
    return nodes;
}

// Usage example
highlightTextWithinIframe('myIframe', 'example');
</script>

</body>

</html>