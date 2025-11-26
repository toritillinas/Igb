# Igb// Codicons
const itemWithIcon = new vscode.TreeItem({
  label: new vscode.MarkdownString('$(star) Starred item', true)
  });

  // Text formatting (must surround the entire string)
  const italicItem = new vscode.TreeItem({
    label: new vscode.MarkdownString('_Italic item_')
    });

    // Formatting and codicons can be combined
    const combined = new vscode.TreeItem({
      label: new vscode.MarkdownString('_~~**$(check) Done $(star)**~~_', true)
      });
      