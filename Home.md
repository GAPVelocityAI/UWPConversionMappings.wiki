# Welcome to the Windows Phone Silverlight to UWP extensibility wiki

This wiki contains documentation on how to create mappings for the *Windows Phone Silverlight to UWP* conversion tool.


## Contents

**Overview**

- [Introduction to mappings](wiki/Introduction-to-mappings)

**Writing mappings**

- [Writing code mappings](wiki/WritingCodeMappings)
- [Writing XAML Mappings](wiki/WritingXamlMappings)
- [Writing a mapping from a sync member to an async member](wiki/Writing-a-mapping-from-a-synchronous-member-to-an-asynchronous-member)
- [Writing a mapping for event handlers](wiki/Writing-a-mapping-for-event-handlers)
- [Writing a mapping for interface implementations](wiki/Writing-a-mapping-for-interface-implementations)
- [Writing a mapping for using an initialization pattern](wiki/Writing-a-mapping-for-using-an-initialization-pattern)
- [Writing a mapping using a completed action pattern](wiki/Writing-a-mapping-using-a-completed-action-pattern)
- [Writing a simple namespace mapping for a control](wiki/Writing-a-simple-namespace-mapping-for-a-control)
- [Writing case based conditional mappings](wiki/Writing-case-based-conditional-mappings)
- [Writing conditional Xaml Mappings](wiki/Writing-conditional-Xaml-Mappings)
- [Writing mappings for namespace import directives](wiki/Writing-mappings-for-namespace-import-directives)
- [Writing mappings for project references](wiki/Writing-mappings-for-project-references)

- [Testing a mapping](wiki/Testing-a-mapping)

- [Common problems when writing mappings](wiki/Common-problems-when-writing-mappings)


**Code Mapping Actions**

- [ActionSequence ](wiki/ActionSequence-Code-Action)
- [AddHelper ](wiki/AddHelper-Code-Action)
- [AddNamespaceImport](wiki/AddNamespaceImport-Code-Mapping-Action)
- [AddPreStatementFromTemplate ](wiki/AddPreStatementFromTemplate-Code-Action)
- [CommentOut](wiki/CommentOut-Code-Mapping-Action)
- [Conditional](wiki/Conditional-Code-Action)
- [Keep Code Mapping Action](wiki/Keep-Code-Mapping-Action)
- [MarkAsNotMapped](wiki/MarkAsNotMapped-Code-Action)
- [RedirectCall](wiki/RedirectCall-Code-Action)
- [RedirectCallToInnerMember](wiki/RedirectCallToInnerMember-Code-Action)
- [RedirectIndexer](wiki/RedirectIndexer-Code-Mapping-Action)
- [RedirectProperty](wiki/RedirectProperty-Code-Mapping-Action)
- [RemoveCurrentStatement](wiki/RemoveCurrentStatement-Code-Mapping-Action)
- [RemoveParameter](wiki/RemoveParameter-Code-Mapping-Action)
- [ReplaceClassUsage](wiki/ReplaceClassUsage-Code-Mapping-Action)
- [ReplaceMethodBodyWithTemplate](wiki/ReplaceMethodBodyWithTemplate-Code-Action)
- [ReplaceParameterDeclarationType](wiki/ReplaceParameterDeclarationType-Code-Action)
- [ReplaceParameterMember](wiki/ReplaceParameterMember-Code-Action)
- [ReplaceParameterValue](wiki/ReplaceParameterValue-Code-Action)
- [ReplaceWithMethodCall](wiki/ReplaceWithMethodCall-Code-Mapping-Action)
- [ReplaceWithProperty](wiki/ReplaceWithProperty-Code-Action)
- [ReplaceWithTemplate](wiki/ReplaceWithTemplate-Code-Action)

**Code Mapping Conditions**

- [ApplyToMethodDeclaration](wiki/ApplyToMethodDeclaration-Code-Mapping-Condition)
- [AllConditionsApply](wiki/AllConditionsApply-Code-Mapping-Condition)
- [AnyConditionApplies](wiki/AnyConditionApplies-Code-Mapping-Condition)
- [ArgumentCount ](wiki/ArgumentCount-Code-Mappings-condition)
- [AssignName ](wiki/AssignName-Code-Mappings-condition)
- [AssignNameToArgumentRange](wiki/AssignNameToArgumentRange-condition)
- [IsExpressionOfType ](wiki/IsExpressionOfType-Code-Mapping-Condition)
- [IsStringLiteralMatchingRegex ](wiki/IsStringLiteralMatchingRegex-Code-Mapping-Condition)
- [IsUsedAsExpression ](wiki/IsUsedAsExpression-Code-Mapping-Condition)
- [WithArgument ](wiki/WithArgument-Code-Mappings-condition)
- [WithAssignment ](wiki/WithAssignment-Code-Mapping-Condition)
- [WithAssignmentLeftSide ](wiki/WithAssignmentLeftSide-Code-Mapping-Condition)
- [WithAssignmentRightSide ](wiki/WithAssignmentRightSide-Code-Mapping-Condition)
- [WithCalledMemberOwner ](wiki/WithCalledMemberOwner-Code-Mapping-Condition)
- [WithCalledMethodExpression ](wiki/WithCalledMethodExpression-Code-Mapping-Condition)
- [WithConstructorCall ](wiki/WithConstructorCall-Code-Mapping-Condition)
- [WithLambdaExpressionBody](wiki/WithLambdaExpressionBody-Mappings-condition)
- [WithLambdaExpressionParameter ](wiki/WithLambdaExpressionParameter-Code-Mapping-Condition)
- [WithLeftSideOfDottedAccess ](wiki/WithLeftSideOfDottedAccess-Code-Mappings-condition)
- [WithMemberInitValue ](wiki/WithMemberInitValue-Code-Mapping-condition)
- [WithMethodCall ](wiki/WithMethodCall-Code-Mappings-condition)

**XAML mapping actions**

- [ActionSequence](wiki/ActionSequence-Xaml-Mapping-Action)
- [AddParentElementResource](wiki/AddParentElementResource-Xaml-Mapping-Action)
- [AddStatementToConstructorFromTemplate](wiki/AddStatementToConstructorFromTemplate-Xaml-Mapping-Action)
- [BindPropertyValueElement Xaml mapping actionaqny](wiki/BindPropertyValueElement-Xaml-mapping-action)
- [ChangeEventHandlerEventArgsType](wiki/ChangeEventHandlerEventArgsType-Xaml-Mapping-Action)
- [CommentOutElement](wiki/CommentOutElement-Xaml-Mapping-Action)
- [CommentOutProperty](wiki/CommentOutProperty-Xaml-Mapping-Action)
- [MarkAsNotMapped](wiki/MarkAsNotMapped-Xaml-Mapping-Action)
- [MoveValueToContentProperty](wiki/MoveValueToContentProperty-Xaml-Mapping-Action)
- [RemoveNamespaceDeclaration](wiki/RemoveNamespaceDeclaration-Xaml-Mapping-Action)
- [RenameElement](wiki/RenameElement-Xaml-Mapping-Action)
- [RenameProperty](wiki/RenameProperty-Xaml-Mapping-Action)
- [ReplaceAttributeValue](wiki/ReplaceAttributeValue-Xaml-Mapping-Action)
- [ReplaceEventHandlerBodyWithTemplate](wiki/ReplaceEventHandlerBodyWithTemplate-Xaml-Mapping-Action)
- [ReplaceEventHandlerParameterMember](wiki/ReplaceEventHandlerParameterMember-Xaml-Mapping-Action)
- [ReplaceNamespaceDeclaration](wiki/ReplaceNamespaceDeclaration-Xaml-Mapping-Action)
- [ReplacePropertyValueWithParentResource](wiki/ReplacePropertyValueWithParentResource-Xaml-Mapping-Action)
- [ReplaceStaticResourceWithThemeResource](wiki/ReplaceStaticResourceWithThemeResource-Xaml-Mapping-Action)
- [SetPropertyValueToComplexElement](wiki/SetPropertyValueToComplexElement-Xaml-Mapping-Action)
- [SetPropertyValueToSimpleValue](wiki/SetPropertyValueToSimpleValue-Xaml-Mapping-Action)
- [WrapContent](wiki/WrapContent-Xaml-Mapping-Action)


**XAML mapping conditions**

- [AnyConditionApplies](wiki/AnyConditionApplies-Xaml-Mapping-Condition)
- [ElementContainsAttribute](wiki/ElementContainsAttribute-Xaml-Mapping-Condition)
- [ElementParent](wiki/ElementParent-Xaml-Mapping-condition)
- [PropertyUsesStaticResource](wiki/PropertyUsesStaticResource-Xaml-Mapping-Condition)

**Misc**

- [Glossary](wiki/Glossary)
