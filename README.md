erDiagram

    UserProfile ||--o{ AgentConversation : has
    ProjectDatabase ||--o{ AgentConversation : owns
    SpecialAgent ||--o{ AgentConversation : runs
    User ||--o{ AgentConversation : participates

    AgentConversation ||--o{ ConversationEvent : logs
    AgentConversation ||--o{ ToolExecution : uses
    AgentConversation ||--o{ HumanHandoff : escalates
    AgentConversation ||--o{ RevenueAttribution : generates
    AgentConversation ||--o{ QualityMetric : monitors

    AgentConversation ||--|| ConversationIntentInsight : has
    AgentConversation ||--|| ProductSignal : reveals
    AgentConversation ||--|| RevenueSignal : indicates
    AgentConversation ||--|| ExperienceQuality : measures
    AgentConversation ||--|| ConversationOutcome : concludes

    SpecialAgent ||--o{ AgentPerformanceSnapshot : aggregates
    AgentConversation ||--o{ LearningSignal : improves

    SubAgent ||--o{ ConversationEvent : acts_in
    SubAgent ||--o{ ToolExecution : executes
    SubAgent ||--o{ HumanHandoff : escalates
    SubAgent ||--o{ QualityMetric : triggers
    SubAgent ||--o{ LearningSignal : generates
