# Contributing to The Binary Restaurant 🍽️

First off, thank you for considering contributing to The Binary Restaurant! It's people like you that make this project better for everyone.

## 📋 Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How Can I Contribute?](#how-can-i-contribute)
- [Development Setup](#development-setup)
- [Pull Request Process](#pull-request-process)
- [Style Guidelines](#style-guidelines)
- [Reporting Bugs](#reporting-bugs)
- [Suggesting Enhancements](#suggesting-enhancements)

## 🤝 Code of Conduct

This project and everyone participating in it is governed by our Code of Conduct. By participating, you are expected to uphold this code. Please report unacceptable behavior to the project maintainers.

### Our Standards

- ✅ Using welcoming and inclusive language
- ✅ Being respectful of differing viewpoints and experiences
- ✅ Gracefully accepting constructive criticism
- ✅ Focusing on what is best for the community
- ✅ Showing empathy towards other community members

## 🚀 How Can I Contribute?

### Reporting Bugs 🐛

Before creating bug reports, please check the existing issues to avoid duplicates. When you create a bug report, include as many details as possible:

- **Use a clear and descriptive title**
- **Describe the exact steps to reproduce the problem**
- **Provide specific examples** (code snippets, screenshots)
- **Describe the behavior you observed** and what you expected
- **Include your environment details** (OS, Python version, etc.)

### Suggesting Enhancements 💡

Enhancement suggestions are tracked as GitHub issues. When creating an enhancement suggestion:

- **Use a clear and descriptive title**
- **Provide a detailed description** of the suggested enhancement
- **Explain why this enhancement would be useful**
- **List any similar features** in other applications if applicable

### Your First Code Contribution 🎯

Unsure where to begin? You can start by looking through these issues:

- **Beginner issues** - Issues labeled `good first issue`
- **Help wanted issues** - Issues labeled `help wanted`

## 💻 Development Setup

1. **Fork the repository**
   ```bash
   # Click the 'Fork' button on GitHub
   ```

2. **Clone your fork**
   ```bash
   git clone https://github.com/YOUR-USERNAME/restaurant.git
   cd restaurant
   ```

3. **Create a branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

4. **Install dependencies**
   ```bash
   pip install pillow
   ```

5. **Make your changes**
   - Write clean, readable code
   - Follow the style guidelines below
   - Test your changes thoroughly

6. **Commit your changes**
   ```bash
   git add .
   git commit -m "Add: Brief description of your changes"
   ```

## 📤 Pull Request Process

1. **Update the README.md** with details of changes if applicable
2. **Update the CHANGES.md** with your modifications
3. **Ensure your code follows** the style guidelines
4. **Test your changes** thoroughly before submitting
5. **Create a Pull Request** with a clear title and description

### PR Title Format
```
[Type] Brief description

Types:
- Feature: New feature
- Fix: Bug fix
- Docs: Documentation changes
- Style: Code style changes (formatting, etc.)
- Refactor: Code refactoring
- Test: Adding or updating tests
- Chore: Maintenance tasks
```

### PR Description Template
```markdown
## Description
Brief description of what this PR does

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Testing
Describe how you tested your changes

## Screenshots (if applicable)
Add screenshots to help explain your changes

## Checklist
- [ ] My code follows the style guidelines
- [ ] I have tested my changes
- [ ] I have updated the documentation
- [ ] My changes generate no new warnings
```

## 🎨 Style Guidelines

### Python Code Style

- **Follow PEP 8** style guide
- **Use meaningful variable names**
- **Add comments** for complex logic
- **Keep functions focused** on a single task
- **Use docstrings** for functions and classes

### Example:
```python
def calculate_order_total(items):
    """
    Calculate the total price of all items in the order.
    
    Args:
        items (list): List of menu items
        
    Returns:
        float: Total price of the order
    """
    total = 0
    for item in items:
        total += prices.get(item, 0)
    return total
```

### Commit Message Guidelines

- Use the present tense ("Add feature" not "Added feature")
- Use the imperative mood ("Move cursor to..." not "Moves cursor to...")
- Limit the first line to 72 characters or less
- Reference issues and pull requests liberally after the first line

### Good Commit Messages:
```
✅ Add payment processing feature
✅ Fix order total calculation bug
✅ Update README with new installation steps
✅ Refactor display functions for better performance
```

### Bad Commit Messages:
```
❌ fixed stuff
❌ updates
❌ asdfgh
❌ WIP
```

## 🧪 Testing

Before submitting your PR:

1. **Run the application** and test all features
2. **Test edge cases** (empty orders, removing items, etc.)
3. **Verify image loading** works correctly
4. **Check receipt generation** produces valid files
5. **Test on different screen sizes** if UI changes were made

## 📝 Documentation

- Update README.md if you add new features
- Add inline comments for complex code
- Update CHANGES.md with your modifications
- Include docstrings for new functions

## 🎯 Priority Areas

We're especially interested in contributions in these areas:

1. **Database Integration** - Add order history tracking
2. **Payment Processing** - Integrate payment gateways
3. **UI Improvements** - Enhance the visual design
4. **Testing** - Add unit and integration tests
5. **Performance** - Optimize image loading and rendering
6. **Accessibility** - Improve keyboard navigation and screen reader support

## 💬 Questions?

Feel free to:
- Open an issue with your question
- Reach out to the maintainers
- Check existing documentation

## 🙏 Thank You!

Your contributions make this project better for everyone. We appreciate your time and effort!

---

**Happy Coding! 🚀**
