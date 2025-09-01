erDiagram
    OP_TRANSACTION ||--o{ FACILITY_MASTER : "has"
    OP_TRANSACTION ||--o{ LOAN_TERMS : "defines"
    OP_TRANSACTION ||--o{ COUNTERPARTY_ROLES : "involves"
    OP_TRANSACTION ||--o{ EVENT : "generates"
    
    FACILITY_MASTER ||--o{ LOAN_TERMS : "contains"
    FACILITY_MASTER ||--o{ COMMITMENT_FEE_SCHEDULE : "has"
    FACILITY_MASTER ||--o{ FACILITY_FEE_MASTER : "includes"
    FACILITY_MASTER ||--o{ TRANCHE_MASTER_CONFIGURABLE_FIELDS_DEF : "configures"
    FACILITY_MASTER ||--o{ LOAN_TERMS_EXTENSION : "extends"
    FACILITY_MASTER ||--o{ FACILITY_MASTER_CONFIGURABLE_FIELDS_DEF : "defines"
    FACILITY_MASTER ||--o{ EVENT : "has_events"
    FACILITY_MASTER ||--o{ BALANCE_COMPARISION : "tracked_in"
    FACILITY_MASTER ||--o{ ACTUAL_FACILITY_IPD : "has_ipd_records"
    FACILITY_MASTER ||--o{ CALCULATION_BREAKDOWN : "has_calculations"
    FACILITY_MASTER ||--o{ FACILITY_CASHFLOW_VIEW : "generates_cashflows"
    FACILITY_MASTER ||--o{ INVESTOR_CASHFLOW_VIEW : "investor_cashflows"
    FACILITY_MASTER ||--o{ INTEREST_PAYMENT_SCHEDULE : "has_payment_schedule"
    
    COMPANY ||--o{ COUNTERPARTY_ROLES : "participates"
    COMPANY ||--o{ OP_TRANSACTION : "involved_in"
    COMPANY ||--o{ CALCULATION_BREAKDOWN : "involved_in_calculations"
    COMPANY ||--o{ INVESTOR_CASHFLOW_VIEW : "has_investor_cashflows"
    
    FACILITY_FEE_MASTER ||--o{ FACILITY_FEE_SCHEDULE : "schedules"
    
    EVENT ||--o{ BALANCE_COMPARISION : "affects_balance"
    
    ACTUAL_FACILITY_IPD ||--o{ CALCULATION_BREAKDOWN : "supports_calculations"
    
    OP_TRANSACTION ||--o{ FACILITY_CASHFLOW_VIEW : "transaction_cashflows"
    
    CODE_VALUE ||--o{ INTEREST_PAYMENT_SCHEDULE : "referenced_by"
    CODE_VALUE ||--o{ LOAN_TERMS : "defines_values"
    CODE_VALUE ||--o{ EVENT : "categorizes"
    CODE_VALUE ||--o{ FACILITY_MASTER : "defines_types"
    
    OP_TRANSACTION {
        string TRANSACTION_ID PK
        date CLOSING_DATE
        string CURRENCY_ID
        string STATUS
        string TRANSACTION_STATUS
        string TRANSACTION_NAME
        string DYNAMIC_TABLE_TYPE
        string SPONSER
    }
    
    FACILITY_MASTER {
        string FACILITY_ID PK
        string TRANSACTION_ID FK
        string BS_TYPE
        string CURRENCY
        string FACILITY_NAME
        date START_DATE
        date END_DATE
        string STATUS
        string UNDERLYING_FACILITY_ID
        boolean IS_TRANCHES_PRESENT
        string ELIGIBLE_CURRENCY
        string GROUP_NAME
    }
    
    LOAN_TERMS {
        string FACILITY_ID FK
        date AVAILABILITY_PERIOD_END_DATE
        date AVAILABILITY_PERIOD_START_DATE
        date CLOSING_DATE
        boolean CLOSING_DATE_INCLUSIVE
        date CLOSING_DATE_NEW
        date EFFECTIVE_DATE
        date MATURITY_DATE
        string MATURITY_DATE_CONVENTION
        boolean MATURITY_DATE_INCLUSIVE
        decimal ALL_IN_RATE_CAP
        decimal ALL_IN_RATE_FLOOR
        decimal BASE_RATE_CAP
        decimal BASE_RATE_FLOOR
        decimal IPD_INTEREST_RATE_TYPE
        string IPD_INTEREST_TYPE
        string IPD_INTERVAL_TENOR
        string IPD_INTERVAL_TYPE
        decimal IPD_MARGIN
        string SNP_RATING
        date SPECIFIC_DATE
        decimal TARGET_AMOUNT
        decimal TARGET_PERCENTAGE
        string TARGET_TYPE
        decimal TOTAL_COMMITMENT
        decimal UNPAID_CASH_INTEREST
        decimal UNPAID_COMMITMENT_FEE
        string PURPOSE
        decimal DEFAULT_RATE
    }
    
    COMPANY {
        string COMPANY_ID PK
        boolean ACTIVE
        string COMPANY_ALIAS
        string COMPANY_NAME
    }
    
    COUNTERPARTY_ROLES {
        string COUNTERPARTY_ROLES_ID PK
        string TRANSACTION_ID FK
        string COMPANY_ID FK
        string CONTACT_ID
        string FACILITY_ID FK
        string DISPLAY_ROLE_STR
        date FROM_DATE
        boolean IS_PRIMARY
        string ROLE
        string ROLE_TYPE
        string STATUS
        string DISPLAY_ROLE
    }
    
    COMMITMENT_FEE_SCHEDULE {
        string FACILITY_ID FK
        decimal COMMITMENT_FEE
        decimal COMMITMENT_FEE_PERCENTAGE
        string DAY_COUNT_CONVENTION
        date EFFECTIVE_END_DATE
        date EFFECTIVE_START_DATE
        date END_DATE
        date START_DATE
        decimal COMMITMENT_FEE_AMOUNT
        string PERCENTAGE_FORMULA
        string SCHEDULE_TYPE
    }
    
    FACILITY_FEE_MASTER {
        string FACILITY_ID FK
        string FEE_CATEGORY
        decimal AMOUNT
        string CHARGED_IN
        string CURRENCY
        string DISPLAY_ROLE
        string EVENT_TYPE
        string FEE_FREQUENCY
        decimal FEE_PERCENTAGE
        string FEE_TYPE
        date FROM_DATE
        boolean GENERATE_EXPENSE
        boolean PART_OF_WATERFALL
        string PAYABLE_TO
        string SCHEDULE_TYPE
        boolean SPLIT
        date TO_DATE
    }
    
    FACILITY_FEE_SCHEDULE {
        string FACILITY_ID FK
        string FEE_CATEGORY
        decimal AMOUNT
        boolean EVENT_CREATED
        string EVENT_IDS
        decimal FEE_PERCENTAGE
        date FROM_DATE
        date TO_DATE
        boolean RUN_THROUGH_WORKFLOW
    }
    
    TRANCHE_MASTER_CONFIGURABLE_FIELDS_DEF {
        string FACILITY_ID FK
        string EXTERNAL_ID
        string PARENT_CONTRACT_ID
        date CONTINUATION_DATE
        string CONTINUATION_DECISION
    }
    
    LOAN_TERMS_EXTENSION {
        string ID PK
        string FACILITY_ID FK
        string DESCRIPTION
        date MATURITY_DATE
    }
    
    FACILITY_MASTER_CONFIGURABLE_FIELDS_DEF {
        string FACILITY_ID FK
        decimal ORIGINAL_COMMITMENT
        string REVOLVING_PERIOD
        string TYPE_OF_LOAN
    }
    
    EVENT {
        string EVENT_ID PK
        string FACILITY_ID FK
        string TRANSACTION_ID FK
        string FEE_CATEGORY
        string DEBIT_ACCOUNT
        string IDENTIFIER
        string EVENT_CATEGORY
        string FEE_TYPE
        string DEBIT_SUB_ACCOUNT
        decimal FINAL_PREPAYMENT_INTEREST
        string DESTINATION_ACCOUNT
        string ENTITY_TYPE
        date FX_DATE
        string DESTINATION_COMPANY_ID
        decimal FX_RATE
        string DESTINATION_SUB_ACCOUNT
        date EVENT_DATE
        decimal FX_RATE_FINAL
        date DISPOSAL_DATE
        string EVENT_DESCRIPTION
        decimal FX_RATE_OVERRIDE
        date APPROVAL_DATE
        string EVENT_ENTRY_TYPE
        string PARENT_EVENT_ID
        decimal BREAK_COST
        string EVENT_SOURCE
        decimal PREPAYMENT_INTEREST
        string BROKER_OF_PURCHASER
        string EVENT_SUB_TYPE
        decimal PREPAYMENT_INTEREST_OVERRIDE
        string BROKER_OF_SELLER
        string EVENT_TYPE
        decimal PREPAYMENT_INTEREST_PAYABLE_ON_IPD
        string INSTRUCTION_METHOD
        string COLLATERAL_TYPE
        decimal PREPAYMENT_PENALTY
        date LAND_REGISTER_ENTRY_DATE
        decimal COMMITMENT_CANCELLATION_FEE
        string STATUS
        string LEDGER_CATEGORY
        decimal COMMITMENT_CANCELLATION_FEE_FINAL
        string LOAN_CURRENCY
        string LEDGER_ITEM
        decimal COMMITMENT_CANCELLATION_FEE_OVERRIDE
        date IPD_END_DATE
        string LEVEL_1_ROUNDING
        boolean COMMITMENT_FEE_CANCELLATION_INCLUSIVE
        decimal EXPENSE_AMOUNT_LOAN_CCY
        string OPERATIONS_ON
        boolean COMMITMENT_FEE_PAYABLE_ON_IPD
        string SYNDICATION_CATEGORY
        boolean TAG_IN_WATERFALL
        string COVENANT_STATUS
        string TYPE_OF_DEAL
        string TEMPLATE_DETAILS_ID
        string CURRENCY
        string TYPE_OF_SALE
        decimal TOTAL_PREPAY_AMOUNT
        date PURCHASE_PRICE_PAYMENT_DATE
        string SIGNATORY_1
        string WATERFALL_SCENARIO_ID
        string PURCHASER
        string SIGNATORY_2
        date SIGNING_DATE
        date SECURITY_RELEASE_DATE
    }
    
    BALANCE_COMPARISION {
        string EVENT_ID FK
        string FACILITY_ID FK
        string BALANCE_TYPE
        decimal AMOUNT
        decimal POST_EVENT_AMOUNT
        decimal PRE_EVENT_AMOUNT
    }
    
    ACTUAL_FACILITY_IPD {
        string FACILITY_ID FK
        string INTEREST_TYPE
        date END_DATE
        string CREATED_BY
        date CREATED_DATE
        string LAST_MODIFIED_BY
        date LAST_MODIFIED_DATE
        decimal ACCRUED_INTEREST_ON_COMMITMENT_FEE
        decimal ACCRUED_INTEREST_ON_DRAWDOWNS
        decimal ACCRUED_INTEREST_ON_EXTERNAL_PIK
        decimal ACCRUED_INTEREST_ON_OPENING_BALANCE
        decimal ACCRUED_INTEREST_ON_PIK
        decimal ACCRUED_INTEREST_ON_PREPAYMENTS
        decimal AMORTISATION_AMOUNT
        decimal AMORTISATION_PAID
        date AMORTISATION_PAID_DATE
        decimal AMORTISATION_PAID_FINAL
        decimal AMORTISATION_UNPAID
        decimal CASH_INTEREST_PAID
        date CASH_INTEREST_PAID_DATE
        decimal CASH_INTEREST_PAID_FINAL
        decimal CASH_INTEREST_UNPAID
        decimal CLOSING_CASH_INTEREST
        decimal CLOSING_COMMITMENT_FEE
        decimal CLOSING_COMMITMENT_FEE_ARREARS
        decimal CLOSING_DEFAULT_INTEREST
        decimal CLOSING_FUNDED_BALANCE
        decimal CLOSING_INTEREST_ARREARS
        decimal CLOSING_OTHER_ARREARS
        decimal CLOSING_PIK_INTEREST
        decimal CLOSING_PRINCIPAL_ARREARS
        decimal CLOSING_UNFUNDED_BALANCE
        decimal COMMITMENT_FEE
        decimal COMMITMENT_FEE_ARREARS_PAID
        date COMMITMENT_FEE_ARREARS_PAID_DATE
        decimal COMMITMENT_FEE_ARREARS_PAID_FINAL
        decimal COMMITMENT_FEE_ARREARS_UNPAID
        decimal COMMITMENT_FEE_FINAL
        decimal COMMITMENT_FEE_PAID
        date COMMITMENT_FEE_PAID_DATE
        decimal COMMITMENT_FEE_PAID_FINAL
        decimal COMMITMENT_FEE_UNPAID
        decimal COMPOUND_CASH_INTEREST
        decimal COMPOUND_COMMITMENT_FEE
        decimal COMPOUND_DEFAULT_INTEREST
        decimal DEFAULT_INTEREST_PAID
        date DEFAULT_INTEREST_PAID_DATE
        decimal DEFAULT_INTEREST_PAID_FINAL
        decimal DEFAULT_INTEREST_UNPAID
        decimal DRAWDOWN_AMOUNT
        decimal DUE_ACCRUED_COMMITMENT_FEE_CAPITALIZED
        decimal DUE_ACCRUED_PIK_INTEREST
        decimal DUE_AMORTISATION
        decimal DUE_CASH_INTEREST
        decimal DUE_COMMITMENT_FEE
        decimal DUE_COMMITMENT_FEE_ARREARS
        decimal DUE_DEFAULT_INTEREST
        decimal DUE_INTEREST_ARREARS
        decimal DUE_OTHER_ARREARS
        decimal DUE_PRINCIPAL_ARREARS
        date EFFECTIVE_END_DATE
        date EFFECTIVE_START_DATE
        decimal TOTAL_FACILITY_EXCLUDING_PREPAYMENTS
        decimal INTEREST_ARREARS_PAID
        date INTEREST_ARREARS_PAID_DATE
        decimal INTEREST_ARREARS_PAID_FINAL
        decimal INTEREST_ARREARS_UNPAID
        boolean LOCKED
        decimal OPENING_CASH_INTEREST
        decimal OPENING_COMMITMENT_FEE_ARREARS
        decimal OPENING_COMMITMENT_FEES
        decimal OPENING_DEFAULT_INTEREST
        decimal OPENING_INTEREST_ARREARS
        decimal OPENING_FUNDED_AMOUNT
        decimal OPENING_FUNDED_AMOUNT_ADJUSTED
        decimal OPENING_OTHER_ARREARS
        decimal OPENING_PIK_INTEREST
        decimal OPENING_PRINCIPAL_ARREARS
        decimal OTHER_ARREARS_PAID
        date OTHER_ARREARS_PAID_DATE
        decimal OTHER_ARREARS_PAID_FINAL
        date PAYMENT_DATE
        decimal PERIOD_COMMITMENT_FEE_CAPITALIZED
        decimal PERIOD_COMMITMENT_FEE_CAPITALIZED_FINAL
        decimal PERIOD_COMMITMENT_FEE_EXTERNAL
        decimal PERIOD_COMMITMENT_FEE_EXTERNAL_FINAL
        decimal PERIOD_DEFAULT_INTEREST_EXTERNAL
        decimal PERIOD_DEFAULT_INTEREST_EXTERNAL_FINAL
        decimal PERIOD_PIK_INTEREST_EXTERNAL
        decimal PERIOD_PIK_INTEREST_EXTERNAL_FINAL
        decimal PIK_FACILITY_INTEREST
        decimal PREPAYMENT_AMOUNT
        decimal PREPAYMENT_INTEREST_PAYABLE_ON_IPD
        boolean SIGNED_OFF
        date START_DATE
        decimal TOTAL_FACILITY_INTEREST
        decimal TOTAL_FACILITY_INTEREST_FINAL
        decimal UNFUNDED_AMOUNT
        decimal UNPAID_CASH_INTEREST
        decimal UNPAID_COMMITMENT_FEE
        decimal UNPAID_COMMITMENT_FEE_ARREARS
        decimal UNPAID_DEFAULT_INTEREST
        decimal UNPAID_INTEREST_ARREARS
        decimal UNPAID_OTHER_ARREARS
        decimal UNPAID_PRINCIPAL
        decimal ACCRUED_INTEREST_ON_EXTERNAL_COMMITMENT_FEE
        decimal BALLOON_PAYMENT
        date FIXING_DATE
        decimal RATE
        decimal RATE_ADJUSTED
        decimal DUE_PREPAYMENT
        decimal COMMITMENT_CANCELLATION_FEE_PAID
        decimal PREPAYMENT_PAID
        decimal ADDITIONAL_CAPITALISED_AMOUNT
        date ADDITIONAL_CAPITALISED_AMOUNT_DATE
        decimal ADDITIONAL_CAPITALISED_AMOUNT_FINAL
        decimal ACCRUED_INTEREST_ON_EXTERNAL_UNPAID_BALANCE
        decimal EXTERNAL_UNPAID_BALANCE
        decimal OTHER_ARREARS_UNPAID
        decimal UNPAID_CASH_INTEREST_FACILITY
        decimal UNPAID_COMMITMENT_FEE_ARREARS_FACILITY
        decimal UNPAID_COMMITMENT_FEE_FACILITY
        decimal UNPAID_DEFAULT_INTEREST_FACILITY
        decimal UNPAID_INTEREST_ARREARS_FACILITY
        decimal UNPAID_OTHER_ARREARS_FACILITY
        decimal UNPAID_PRINCIPAL_FACILITY
    }
    
    CALCULATION_BREAKDOWN {
        string BREAKDOWN_ID PK
        string FACILITY_ID FK
        string COMPANY_ID FK
        string CREATED_BY
        date CREATED_DATE
        string LAST_MODIFIED_BY
        date LAST_MODIFIED_DATE
        decimal ALL_IN_RATE
        decimal ANNUALISED_CUMULATIVE_COMPOUNDED_DAILY_RATE
        string BENCHMARK
        decimal BENCHMARK_RATE
        decimal BENCHMARK_RATE_ORIGINAL
        decimal CALCULATED_DAILY_NON_CUMULATIVE_COMPOUNDED_RFR_RATE
        integer CALENDAR_DAYS
        integer CALENDAR_DAYS_IN_OBSERVATION_PERIOD
        string CALL_ID
        decimal COMPOUNDING_FACTOR
        integer COUNTERPARTY_COUNT
        decimal CREDIT_ADJUSTMENT_SPREAD
        decimal CREDIT_ADJUSTMENT_SPREAD_INTEREST
        integer CUMULATIVE_INTEREST_PERIOD_DAYS
        integer CUMULATIVE_OBSERVATION_PERIOD_DAYS
        decimal DAILY_ALL_IN_RATE
        decimal DAILY_NON_CUMULATIVE_COMPOUNDED_RFR_RATE
        date END_DATE
        date START_DATE
        date FIXING_DATE
        decimal INTEREST
        string INTEREST_RATE_TYPE
        string INTEREST_TYPE
        date IPD_END_DATE
        decimal MARGIN
        decimal MARGIN_INTEREST
        decimal MARGIN_RATE
        decimal NOTIONAL
        date OBSERVATION_DATE
        date RATE_PUBLISHED_DATE
        string RESET_TYPE
        decimal RFR_INTEREST_USING_DNCCRI
        string TYPE
        decimal UNANNUALISED_CUMULATIVE_COMPOUNDED_DAILY_RATE
        decimal UNANNUALIZED_RFR
        decimal YEAR_FRACTION
    }
    
    FACILITY_CASHFLOW_VIEW {
        string FACILITY_ID FK
        string TRANSACTION_ID FK
        date CASHFLOW_DATE
        decimal CASHFLOW_AMOUNT
        string CASHFLOW_TYPE
        string CURRENCY
        string STATUS
        string DESCRIPTION
        date CREATED_DATE
        string CREATED_BY
    }
    
    INVESTOR_CASHFLOW_VIEW {
        string FACILITY_ID FK
        string COMPANY_ID FK
        string INVESTOR_ID
        date CASHFLOW_DATE
        decimal CASHFLOW_AMOUNT
        string CASHFLOW_TYPE
        string CURRENCY
        decimal OWNERSHIP_PERCENTAGE
        string STATUS
        string DESCRIPTION
        date CREATED_DATE
        string CREATED_BY
    }
    
    INTEREST_PAYMENT_SCHEDULE {
        string IPD_ID PK
        string FACILITY_ID FK
        string BENCHMARK
        decimal CREDIT_ADJUSTMENT_SPREAD
        string DAY_COUNT_CONVENTION
        decimal DEFAULT_RATE
        date EFFECTIVE_END_DATE
        date EFFECTIVE_START_DATE
        date END_DATE
        date START_DATE
        date FIXING_DATE
        integer FIXING_LAG
        string HOLIDAY_ADJUSTMENT
        string HOLIDAY_CONVENTION
        string INTEREST_RATE_TYPE
        decimal MARGIN
        string SCHEDULE_TYPE
        date PAYMENT_DATE
        decimal ALL_IN_RATE_CAP
        decimal ALL_IN_RATE_FLOOR
        decimal BASE_RATE_CAP
        decimal BASE_RATE_FLOOR
        integer ROUNDING_DPS
        string ROUNDING_RULE
        decimal CASH_COMPONENT
        boolean IS_COMPOUND_INTEREST_CALCULATED
        date CONVERSION_DATE
        decimal COMPOUNDED_RATE_CAP
        decimal COMPOUNDED_RATE_FLOOR
    }
    
    CODE_VALUE {
        string CODE_VALUE_ID PK
        string CREATED_BY
        date CREATED_DATE
        string LAST_MODIFIED_BY
        date LAST_MODIFIED_DATE
        boolean ACTIVE
        string ALIASES
        string CODE_VALUE
        string CODE_VALUE_KEY
        string DESCRIPTION
        string EXTRA_FIELD_VALUE_1
        string EXTRA_FIELD_VALUE_2
        integer LEVEL
        decimal MAX_VALUE
        decimal MIN_VALUE
        string CODE_SET_ID
        string CODE_VALUE_PARENT_ID
    }
