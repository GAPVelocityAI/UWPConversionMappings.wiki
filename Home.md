# Welcome to the Windows Phone Silverlight to UWP extensibility wiki

This wiki contains documentation on how to create mappings for the *Windows Phone Silverlight to UWP* conversion tool.


## Contents

** Overview **

- [Introduction to mappings](wiki/Introduction-to-mappings)

** Writing mappings **

- [Writing code mappings](wiki/WritingCodeMappings.md)
- [Writing XAML Mappings](wiki/WritingXamlMappings.md)
- [Writing a mapping for event handlers](wiki/Writing-a-mapping-for-event-handlers.md)
- [Writing a mapping for interface implementations](wiki/Writing-a-mapping-for-interface-implementations.md)
- [Writing a mapping for using an initialization pattern](wiki/Writing-a-mapping-for-using-an-initialization-pattern.md)
- [Writing a mapping from a sync member to an async member](wiki/Writing-a-mapping-from-a-synchronous-member-to-an-asynchronous-member.md)
- [Writing a mapping using a completed action pattern](wiki/Writing-a-mapping-using-a-completed-action-pattern.md)
- [Writing a simple namespace mapping for a control](wiki/Writing-a-simple-namespace-mapping-for-a-control.md)
- [Writing case based conditional mappings](wiki/Writing-case-based-conditional-mappings.md)
- [Writing conditional Xaml Mappings](wiki/Writing-conditional-Xaml-Mappings.md)
- [Writing mappings for namespace import directives](wiki/Writing-mappings-for-namespace-import-directives.md)
- [Writing mappings for project references](wiki/Writing-mappings-for-project-references.md)

- [Testing a mapping](wiki/Testing-a-mapping.md)

- [Common problems when writing mappings](wiki/Common-problems-when-writing-mappings.md)


** Code Mapping Actions **

- [ActionSequence ](wiki/ActionSequence-Code-Action.md)
- [AddHelper ](wiki/AddHelper-Code-Action.md)
- [AddNamespaceImport](wiki/AddNamespaceImport-Code-Mapping-Action.md)
- [AddPreStatementFromTemplate ](wiki/AddPreStatementFromTemplate-Code-Action.md)
- [CommentOut](wiki/CommentOut-Code-Mapping-Action.md)
- [Conditional](wiki/Conditional-Code-Action.md)
- [Keep Code Mapping Action](wiki/Keep-Code-Mapping-Action.md)
- [MarkAsNotMapped](wiki/MarkAsNotMapped-Code-Action.md)
- [RedirectCall](wiki/RedirectCall-Code-Action.md)
- [RedirectCallToInnerMember](wiki/RedirectCallToInnerMember-Code-Action.md)
- [RedirectIndexer](wiki/RedirectIndexer-Code-Mapping-Action.md)
- [RedirectProperty](wiki/RedirectProperty-Code-Mapping-Action.md)
- [RemoveCurrentStatement](wiki/RemoveCurrentStatement-Code-Mapping-Action.md)
- [RemoveParameter](wiki/RemoveParameter-Code-Mapping-Action.md)
- [ReplaceClassUsage](wiki/ReplaceClassUsage-Code-Mapping-Action.md)
- [ReplaceMethodBodyWithTemplate](wiki/ReplaceMethodBodyWithTemplate-Code-Action.md)
- [ReplaceParameterDeclarationType](wiki/ReplaceParameterDeclarationType-Code-Action.md)
- [ReplaceParameterMember](wiki/ReplaceParameterMember-Code-Action.md)
- [ReplaceParameterValue](wiki/ReplaceParameterValue-Code-Action.md)
- [ReplaceWithMethodCall](wiki/ReplaceWithMethodCall-Code-Mapping-Action.md)
- [ReplaceWithProperty](wiki/ReplaceWithProperty-Code-Action.md)
- [ReplaceWithTemplate](wiki/ReplaceWithTemplate-Code-Action.md)

** Code Mapping Conditions **

- [AllConditionsApply ](wiki/AllConditionsApply-Code-Mapping-Condition.md)
- [ArgumentCount ](wiki/ArgumentCount-Code-Mappings-condition.md)
- [AssignName ](wiki/AssignName-Code-Mappings-condition.md)
- [AssignNameToArgumentRange](wiki/AssignNameToArgumentRange-condition.md)
- [IsExpressionOfType ](wiki/IsExpressionOfType-Code-Mapping-Condition.md)
- [IsStringLiteralMatchingRegex ](wiki/IsStringLiteralMatchingRegex-Code-Mapping-Condition.md)
- [WithArgument ](wiki/WithArgument-Code-Mappings-condition.md)
- [WithAssignment ](wiki/WithAssignment-Code-Mapping-Condition.md)
- [WithAssignmentLeftSide ](wiki/WithAssignmentLeftSide-Code-Mapping-Condition.md)
- [WithAssignmentRightSide ](wiki/WithAssignmentRightSide-Code-Mapping-Condition.md)
- [WithCalledMemberOwner ](wiki/WithCalledMemberOwner-Code-Mapping-Condition.md)
- [WithCalledMethodExpression ](wiki/WithCalledMethodExpression-Code-Mapping-Condition.md)
- [WithConstructorCall ](wiki/WithConstructorCall-Code-Mapping-Condition.md)
- [WithLambdaExpressionBody](wiki/WithLambdaExpressionBody-Mappings-condition.md)
- [WithLambdaExpressionParameter ](wiki/WithLambdaExpressionParameter-Code-Mapping-Condition.md)
- [WithLeftSideOfDottedAccess ](wiki/WithLeftSideOfDottedAccess-Code-Mappings-condition.md)
- [WithMemberInitValue ](wiki/WithMemberInitValue-Code-Mapping-condition.md)
- [WithMethodCall ](wiki/WithMethodCall-Code-Mappings-condition.md)

** XAML mapping actions **

- [ActionSequence](wiki/ActionSequence-Xaml-Mapping-Action.md)
- [AddStatementToConstructorFromTemplate](wiki/AddStatementToConstructorFromTemplate-Xaml-Mapping-Action.md)
- [BindPropertyValueElement Xaml mapping action](wiki/BindPropertyValueElement-Xaml-mapping-action.md)
- [ChangeEventHandlerEventArgsType](wiki/ChangeEventHandlerEventArgsType-Xaml-Mapping-Action.md)
- [CommentOutElement](wiki/CommentOutElement-Xaml-Mapping-Action.md)
- [CommentOutProperty](wiki/CommentOutProperty-Xaml-Mapping-Action.md)
- [MarkAsNotMapped](wiki/MarkAsNotMapped-Xaml-Mapping-Action.md)
- [MoveValueToContentProperty](wiki/MoveValueToContentProperty-Xaml-Mapping-Action.md)
- [RemoveNamespaceDeclaration](wiki/RemoveNamespaceDeclaration-Xaml-Mapping-Action.md)
- [RenameElement](wiki/RenameElement-Xaml-Mapping-Action.md)
- [RenameProperty](wiki/RenameProperty-Xaml-Mapping-Action.md)
- [ReplaceAttributeValue](wiki/ReplaceAttributeValue-Xaml-Mapping-Action.md)
- [ReplaceEventHandlerBodyWithTemplate](wiki/ReplaceEventHandlerBodyWithTemplate-Xaml-Mapping-Action.md)
- [ReplaceEventHandlerParameterMember](wiki/ReplaceEventHandlerParameterMember-Xaml-Mapping-Action.md)
- [ReplaceNamespaceDeclaration](wiki/ReplaceNamespaceDeclaration-Xaml-Mapping-Action.md)
- [ReplacePropertyValueWithParentResource](wiki/ReplacePropertyValueWithParentResource-Xaml-Mapping-Action.md)
- [ReplaceStaticResourceWithThemeResource](wiki/ReplaceStaticResourceWithThemeResource-Xaml-Mapping-Action.md)
- [SetPropertyValueToComplexElement](wiki/SetPropertyValueToComplexElement-Xaml-Mapping-Action.md)
- [SetPropertyValueToSimpleValue](wiki/SetPropertyValueToSimpleValue-Xaml-Mapping-Action.md)
- [WrapContent](wiki/WrapContent-Xaml-Mapping-Action.md)


** XAML mapping conditions **

- [AnyConditionApplies](wiki/AnyConditionApplies-Xaml-Mapping-Condition.md)
- [ElementContainsAttribute](wiki/ElementContainsAttribute-Xaml-Mapping-Condition.md)
- [ElementParent](wiki/ElementParent-Xaml-Mapping-condition.md)
- [PropertyUsesStaticResource](wiki/PropertyUsesStaticResource-Xaml-Mapping-Condition.md)

** Misc **

- [Glossary](wiki/Glossary)
