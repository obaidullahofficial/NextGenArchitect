# NextGenArchitect - Complete Classes Documentation

**Total Classes: 36** (30 Backend Python + 6 Frontend JavaScript)

---

## BACKEND - PYTHON CLASSES (30 Classes)

### AI Module (1 Class)

#### TreeNode
- **Purpose**: Binary tree node data structure used in genetic algorithm-based floor plan generation. Represents hierarchical spatial divisions in floor plans by storing room/space values in tree nodes. Used in combination with permutation and split genes to generate varied floor plan configurations. The tree structure allows for recursive binary space partitioning to create room layouts that respect user constraints and optimize space allocation.
- **File**: `backend/ai/floorplan_ai.py` (Line 26)
- **Key Functionality**:
  - Stores room/space data as node values
  - `maketree()`: Recursively builds tree structure using permutations and split genes
  - Supports cloning for genetic algorithm operations
  - Converts tree structure to string representation for analysis
- **Used In**: Genetic algorithm for AI-driven floor plan generation
- **Related Functions**: `cloneBinaryTree()`, `getString()`, `allPossibleFBT()`, `getNthPermutation()`

---

### Controllers (13 Classes)

#### AdvertisementController
- **Purpose**: Manages the complete lifecycle of advertisements submitted by societies. Handles advertisement creation with plan-based pricing, validates required fields (title, featured image, plan selection), automatically links advertisements to society profiles, calculates start/end dates based on selected plans, manages impressions tracking, and handles status workflows (pending, approved, rejected, active, expired). Integrates with AdvertisementPlan model to retrieve pricing information and duration details. Validates plan availability before creating advertisements.
- **File**: `backend/controllers/advertisement_controller.py` (Line 7)
- **Key Responsibilities**:
  - Validate advertisement request data
  - Link advertisements to society profiles
  - Calculate advertisement duration based on plans
  - Store pricing and plan information
  - Track impressions and engagement metrics
  - Manage advertisement status lifecycle
- **Key Methods**: `create_advertisement()`, `get_advertisements()`, `get_active_advertisements()`, `update_advertisement()`, `delete_advertisement()`, `update_status()`, `increment_impressions()`

#### AdvertisementPlanController
- **Purpose**: Admin functionality to create and manage advertisement pricing plans
- **File**: `backend/controllers/advertisement_plan_controller.py` (Line 5)
- **Key Methods**: `create_plan()`, `get_plans()`, `update_plan()`, `delete_plan()`

#### ApprovalRequestController
- **Purpose**: Manages floor plan submission and approval workflow for architectural designs. Handles floor plan approval requests with status tracking (Pending, Approved, Rejected, In Review). Stores floor plan data in JSON format directly in database. Enriches requests with plot and society information for frontend display. Validates floor plan submissions and links them to specific plots. Provides admin interface for reviewing and approving/rejecting floor plans with comments. Tracks reviewer information and review timestamps. Supports file upload handling and filename extraction.
- **File**: `backend/controllers/approval_request_controller.py` (Line 13)
- **Key Responsibilities**:
  - Create floor plan approval requests
  - Enrich requests with plot/society data
  - Track approval status
  - Manage admin approval workflow
  - Store floor plan data
  - Handle file uploads
  - Provide request filtering
- **Key Methods**: `_enrich_requests()`, `_extract_filename()`, `create_approval_request()`, `get_requests()`, `approve_request()`, `reject_request()`, `add_admin_comments()`

#### ComplianceController
- **Purpose**: Enforces Pakistan building regulations and compliance rules at the society and plot level. Allows sub-admins to define building compliance rules based on plot size (marla dimensions). Supports both general compliance rules (by marla size) and plot-specific rules. Prevents duplicate compliance rules per society+plot/marla combination. Validates compliance data before insertion. Manages compliance status (active/inactive). Provides compliance rules retrieval for specific societies. Integrates with Compliance model which stores detailed building specifications including ground coverage, setbacks, room requirements, and area allocations.
- **File**: `backend/controllers/compliance_controller.py` (Line 9)
- **Key Responsibilities**:
  - Define building regulations by plot size
  - Prevent duplicate compliance rules
  - Validate compliance specifications
  - Manage plot-specific vs general rules
  - Support sub-admin compliance management
  - Provide compliance rule retrieval
- **Key Methods**: `create_compliance()`, `get_society_compliances()`, `get_compliance_by_plot()`, `update_compliance()`, `delete_compliance()`, `validate_against_compliance()`

#### PaymentController
- **Purpose**: Integrates Stripe payment gateway for processing advertisement plan payments. Converts Pakistani Rupees (PKR) to USD for Stripe processing. Creates Stripe checkout sessions with product information, pricing, and metadata. Validates minimum payment amount ($0.50 USD). Handles payment success/cancellation redirects with session IDs. Stores payment metadata including conversion rates and plan information. Handles Stripe errors gracefully. Supports webhook handling for payment confirmations. Updates advertisement status upon successful payment.
- **File**: `backend/controllers/payment_controller.py` (Line 11)
- **Key Responsibilities**:
  - Create Stripe checkout sessions
  - Convert PKR to USD currency
  - Validate minimum payment amounts
  - Handle payment callbacks
  - Store payment metadata
  - Update advertisement status
  - Handle payment errors
- **Key Methods**: `create_checkout_session()`, `handle_payment_webhook()`, `verify_payment()`, `create_payment_intent()`, `get_payment_status()`

#### PlotController
- **Purpose**: Comprehensive plot management system for societies to create, update, and retrieve residential plots. Handles both form-data (file uploads) and JSON data. Manages plot creation with detailed specifications including plot number, area, marla size, dimensions, pricing, and status. Processes image uploads converting them to base64 for database storage. Validates descriptions with word count requirements. Supports plot-floorplan associations including PDF and JSON templates. Manages plot status transitions (Available, Reserved, Sold). Normalizes description data and handles plot inheritance from society profiles. Integrates with UserProfileController for file validation.
- **File**: `backend/controllers/plot_controller.py` (Line 33)
- **Key Responsibilities**:
  - Handle form-data and JSON request processing
  - Validate plot specifications and dimensions
  - Process and store image uploads as base64
  - Manage plot status and availability
  - Link plots to society profiles
  - Support floor plan template associations
  - Normalize and validate descriptions
- **Key Methods**: `create_plot()`, `get_plots()`, `get_plot_by_id()`, `update_plot()`, `delete_plot()`, `get_plots_by_society()`, `get_plot_status()`, `update_plot_status()`

#### ReviewController
- **Purpose**: Manages society reviews and ratings submitted by users. Prevents duplicate reviews from same user for same society. Supports creating new reviews with rating (1-5) and comment text. Handles review updates and deletions. Provides filtering and pagination for review retrieval by society, user, or rating range. Calculates aggregate society ratings from individual reviews. Validates user permissions for updating/deleting their own reviews. Tracks review creation and update timestamps. Ensures data consistency for rating calculations.
- **File**: `backend/controllers/review_controller.py` (Line 8)
- **Key Responsibilities**:
  - Validate one review per user per society
  - Create, update, delete reviews
  - Filter reviews by various criteria
  - Calculate society ratings
  - Manage review pagination
  - Track review timestamps
- **Key Methods**: `create_review()`, `get_all_reviews()`, `get_society_reviews()`, `get_user_reviews()`, `update_review()`, `delete_review()`, `get_average_rating()`

#### SocietyProfileController
- **Purpose**: Manages society profile creation and updates derived from approved registration forms. Creates initial society profiles from registration form data for newly approved societies. Links profiles to user accounts via user_id. Supports profile updates including amenities, contact information, pricing ranges, and logo. Manages profile completion status tracking. Handles profile retrieval for individual societies. Validates profile data before storage. Provides society profile lookup by user email or society ID.
- **File**: `backend/controllers/society_profile_controller.py` (Line 7)
- **Key Responsibilities**:
  - Create profiles from registration forms
  - Link profiles to user accounts
  - Update profile information
  - Manage amenities and contact data
  - Track profile completion status
  - Validate profile data
- **Key Methods**: `create_profile_from_registration()`, `get_profile()`, `update_profile()`, `delete_profile()`, `get_profile_by_user()`, `update_amenities()`

#### SocietyRegistrationFormController
- **Purpose**: Manages complete society registration workflow from initial submission to approval. Handles new society registrations by validating all required fields (name, type, registration number, established date, authority, contact, website, city, land acquisition status, procurement status). Supports both direct registration and signup with user account creation. Tracks registration status (pending, approved, rejected) throughout the process. Links registrations to user accounts. Provides retrieval of registration forms for logged-in users. Manages NOC (No Objection Certificate) document tracking. Handles rejection/approval workflows.
- **File**: `backend/controllers/society_registration_form_controller.py` (Line 10)
- **Key Responsibilities**:
  - Validate required registration fields
  - Track registration status
  - Link registrations to users
  - Support signup workflows
  - Manage approval/rejection
  - Handle NOC documents
- **Key Methods**: `register_society()`, `signup_society()`, `get_my_society()`, `approve_registration()`, `reject_registration()`, `update_registration()`, `get_all_registrations()`

#### SubscriptionController
- **Purpose**: Manages subscription plan creation and user subscription workflows. Allows admins to create subscription tiers (basic, premium, enterprise) with pricing, duration, and ad limits. Validates plan data including price, duration, and ad limit requirements. Supports plan status management (active, inactive). Enables users to subscribe to plans with automatic duration calculation. Tracks subscription start and end dates. Manages subscription renewals and cancellations. Validates subscription limits during advertisement creation. Provides plan retrieval for users and admin listing.
- **File**: `backend/controllers/subscription_controller.py` (Line 6)
- **Key Responsibilities**:
  - Create subscription tiers
  - Validate plan specifications
  - Manage user subscriptions
  - Track subscription duration
  - Validate ad limits
  - Handle renewals
  - Provide plan management
- **Key Methods**: `create_plan()`, `get_plans()`, `update_plan()`, `delete_plan()`, `subscribe_user()`, `get_user_subscription()`, `check_ad_limit()`

#### UserController
- **Purpose**: Core user account management including user creation, authentication, and account operations. Handles user registration with email uniqueness validation. Implements password hashing using werkzeug security for safe credential storage. Supports role-based user creation (user, society, admin). Implements user authentication with password verification. Generates and validates JWT tokens for session management. Provides user profile retrieval and account updates. Handles password reset workflows. Pre-verifies admin-created users while marking self-registered users as unverified. Manages user role assignments and permissions.
- **File**: `backend/controllers/user_controller.py` (Line 7)
- **Key Responsibilities**:
  - Create user accounts with role assignment
  - Hash and validate passwords
  - Authenticate users
  - Manage JWT tokens
  - Handle password resets
  - Validate email uniqueness
  - Manage user roles
- **Key Methods**: `create_user()`, `authenticate_user()`, `get_user()`, `update_user()`, `delete_user()`, `reset_password()`, `verify_user()`

#### UserProfileController
- **Purpose**: Comprehensive user profile management with document upload support for verification. Handles creation and updates of detailed user profiles including personal information, contact details, and identification documents. Supports file uploads for profile images, CNIC (national ID) front and back photos, and JSON floor plan files. Organizes uploaded files into user-specific directories with UUID-based unique naming. Validates file types (png, jpg, jpeg, pdf, json) before storage. Manages file paths and URLs for database storage. Tracks verification status of user profiles. Provides approval request enrichment with user information.
- **File**: `backend/controllers/user_profile_controller.py` (Line 17)
- **Key Responsibilities**:
  - Create and update user profiles
  - Handle file uploads
  - Validate document types
  - Manage file organization
  - Track verification status
  - Enrich profile data
- **Key Methods**: `create_or_update_profile()`, `upload_documents()`, `_save_file()`, `_allowed_file()`, `get_profile()`, `verify_profile()`

#### UserActivityController
- **Purpose**: Tracks and analyzes user engagement and activity patterns within the platform. Records user actions including logins, profile updates, advertisement creation, reviews, and other platform interactions. Stores activity metadata for detailed tracking. Provides activity history retrieval for individual users. Generates engagement analytics and statistics. Supports activity filtering by type and date range. Analyzes user behavior patterns to understand platform usage.
- **File**: `backend/controllers/user_profile_controller.py` (Line 147)
- **Key Responsibilities**:
  - Log user activities
  - Store activity metadata
  - Retrieve activity history
  - Generate engagement statistics
  - Filter activities
  - Analyze usage patterns
- **Key Methods**: `log_activity()`, `get_activity_history()`, `get_activity_stats()`, `analyze_engagement()`, `get_user_timeline()`

---

### Models (13 Classes)

#### Advertisement
- **Purpose**: Represents advertisement documents storing all advertisement information in MongoDB. Tracks advertisement lifecycle from creation to expiration. Stores title, featured image, description, status (pending, approved, active, expired, rejected), impressions count, and engagement metrics. Links advertisements to society profiles, associated advertisement plans, pricing information, and user email. Calculates start and end dates based on plan duration. Provides methods to update status, increment impressions, and retrieve advertisements by various filters. Implements the Advertisement data persistence layer with database query methods.
- **File**: `backend/models/advertisement.py` (Line 6)
- **Database Collection**: `advertisements` in MongoDB
- **Key Fields**: `title`, `featured_image`, `description`, `society_id`, `user_email`, `plan_id`, `plan_name`, `price`, `status`, `start_date`, `end_date`, `impressions`, `created_at`, `updated_at`
- **Key Methods**: `create_advertisement()`, `get_advertisement_by_id()`, `get_by_society()`, `update_status()`, `increment_impressions()`, `get_active_advertisements()`

#### AdvertisementPlan
- **Purpose**: Represents advertisement pricing and plan models in MongoDB. Stores plan configurations including name, description, pricing in PKR, duration in days, and activity status. Allows admins to create multiple plan tiers with different pricing and durations. Provides methods to retrieve plans by ID, list active plans, and manage plan lifecycle. Implements business logic for plan validation and storage. Each plan defines the cost and duration for society advertisement submissions.
- **File**: `backend/models/advertisement_plan.py` (Line 6)
- **Database Collection**: `advertisement_plans` in MongoDB
- **Key Fields**: `name`, `description`, `price`, `duration_days`, `is_active`, `created_at`, `updated_at`
- **Key Methods**: `create_plan()`, `get_plan_by_id()`, `list_active_plans()`, `update_plan()`, `delete_plan()`, `get_all_plans()`

#### ApprovalRequest
- **Purpose**: Data model for floor plan approval requests and submission tracking. Stores floor plan design submissions with associated metadata including user ID, society ID, plot ID, design type, and floor plan data (stored as JSON). Tracks approval status throughout review process (Pending, Approved, Rejected, In Review). Records admin reviews including reviewer ID, review comments, and review timestamp. Supports file uploads with filename tracking. Maintains audit trail with creation and update timestamps. Implements serialization methods for database storage and API responses.
- **File**: `backend/models/approval_request.py` (Line 5)
- **Database Collection**: `approval_requests` in MongoDB
- **Key Fields**: `user_id`, `society_id`, `plot_id`, `floor_plan_data`, `status`, `admin_comments`, `reviewed_by`, `reviewed_at`, `request_date`, `created_at`, `updated_at`
- **Key Methods**: `to_dict()`, `from_dict()`, `validate()`

#### Compliance
- **Purpose**: Data model for Pakistan building compliance rules and regulations specific to plot sizes. Stores comprehensive building regulations including plot dimensions (auto-calculated from marla size), ground coverage percentages, mandatory setbacks (front, rear, left, right), open space requirements, and building height limits. Defines room count requirements (bedrooms, bathrooms, living rooms, kitchens, etc.) and minimum area allocations per room type. Supports room connectivity requirements and additional society-specific rules. Allows both general compliance rules (by marla size) and plot-specific rules. Provides standard marla dimension lookup table. Validates compliance specifications before storage. Tracks creation and modification history.
- **File**: `backend/models/compliance.py` (Line 4)
- **Database Collection**: `compliances` in MongoDB
- **Key Fields**: `society_id`, `marla_size`, `plot_id`, `max_ground_coverage`, `front_setback`, `rear_setback`, `side_setback_left`, `side_setback_right`, `min_open_space`, `max_building_height`, `bedrooms`, `bathrooms`, `bedroom_area`, `bathroom_area`, `roomConnections`, `additional_rules`, `created_by`, `is_active`, `created_at`, `updated_at`
- **Standard Marla Sizes**: 5M, 6M, 7M, 8M, 9M, 10M, 11M, 12M...20M (1 Kanal) with predefined dimensions
- **Key Methods**: `get_marla_dimensions()`, `to_dict()`, `validate()`

#### EmailVerification
- **Purpose**: Data model for email verification codes with automatic expiration using MongoDB TTL (Time To Live) indexes. Generates and stores 6-digit verification codes for user email verification during registration and login workflows. Implements automatic code expiration after 10 minutes by default (configurable). Tracks code creation timestamp, expiration timestamp, and usage status. Supports marking codes as used to prevent reuse. Integrates with MongoDB TTL feature for automatic document cleanup after expiration. Provides secure verification code management without external email service dependencies.
- **File**: `backend/models/email_verification.py` (Line 7)
- **Database Collection**: `email_verifications` in MongoDB with TTL index on `expires_at`
- **Key Fields**: `email`, `code`, `created_at`, `expires_at`, `is_used`
- **Default Expiration**: 10 minutes
- **Key Methods**: `__init__()`, database TTL index creation
- **Auto-Cleanup**: MongoDB TTL index automatically removes expired documents

#### Plot
- **Purpose**: Comprehensive data model representing residential plots within a society. Stores plot specifications including plot number, societyId, pricing, status (Available, Reserved, Sold), plot type (Residential, Commercial), area, marla size, and physical dimensions (x and y in feet). Supports plot images stored as base64. Links to floor plan templates (PDF and JSON formats) and saved floor plans. Maintains plot description as list of features/details with word count tracking. Tracks creation and update timestamps. Provides serialization for database storage and API responses. Essential for plot management and floor plan association workflows.
- **File**: `backend/models/plot.py` (Line 4)
- **Database Collection**: `plots` in MongoDB
- **Key Fields**: `plot_number`, `societyId`, `price`, `status`, `type`, `area`, `marla_size`, `dimension_x`, `dimension_y`, `description`, `image` (base64), `pdf_template`, `json_template`, `saved_floorplan_id`, `saved_floorplan_name`, `created_at`, `updated_at`
- **Status Values**: `Available`, `Reserved`, `Sold`, `Maintenance`
- **Key Methods**: `to_dict()`, `from_dict()`, `validate_dimensions()`

#### Review
- **Purpose**: Data model representing society reviews and ratings submitted by users. Stores review information including society ID being reviewed, reviewer email, rating (numeric scale), and review comment text. Maintains creation and optional update timestamps for audit trail. Prevents duplicate reviews from same user for same society at controller level. Implements serialization for database storage and API responses. Supports review filtering by society or user. Provides aggregate rating calculations for society profiles.
- **File**: `backend/models/review.py` (Line 5)
- **Database Collection**: `reviews` in MongoDB
- **Key Fields**: `society_id`, `user_email`, `rating`, `comment`, `created_at`, `updated_at`
- **Rating Scale**: Numeric (typically 1-5 stars)
- **Key Methods**: `to_dict()`, `from_dict()`

#### SocietyProfile
- **Purpose**: Comprehensive data model for complete society information and public profile presentation. Stores society identity information including name, description, location, available plot count, and pricing ranges. Manages contact information (contact name, phone number, head office address), society logo/branding, and amenities list. Tracks profile completion status for workflow management. Links to associated user account via user_id. Provides methods to create profiles from registration data and serialize for API responses. Serves as the public-facing society profile accessible to potential buyers/users browsing societies.
- **File**: `backend/models/society_profile.py` (Line 4)
- **Database Collection**: `society_profiles` in MongoDB
- **Key Fields**: `user_id`, `name`, `description`, `location`, `available_plots`, `price_range`, `society_logo`, `amenities`, `contact_name`, `contact_number`, `head_office_address`, `is_complete`, `created_at`, `updated_at`
- **Key Methods**: `to_dict()`, `create_from_registration()`, `validate()`

#### SocietyRegistrationForm
- **Purpose**: Data model for society registration submissions and approval workflow tracking. Captures initial society registration information including name, type, registration number, establishment date, regulatory authority, contact details, website, city, and compliance status (land acquisition, procurement). Tracks registration status throughout approval process (pending, approved, rejected). Manages NOC (No Objection Certificate) document references. Links registration to user account via user_id and user_email. Provides conversion to dictionary format for storage and API responses.
- **File**: `backend/models/society_registration_form.py` (Line 1)
- **Database Collection**: `society_registration_forms` in MongoDB
- **Key Fields**: `name`, `type`, `regNo`, `established`, `authority`, `contact`, `website`, `city`, `status`, `noc_issued`, `noc_document`, `user_id`, `user_email`, `land_acquisition_status`, `procurement_status`
- **Status Values**: `pending`, `approved`, `rejected`
- **Key Methods**: `to_dict()`

#### SubscriptionPlan
- **Purpose**: Data model for user subscription plan management with tiered pricing. Stores subscription plan configurations including name, description, pricing in PKR, duration in days, and advertisement limits per subscription period. Supports plan types (basic, premium, enterprise) for different user segments. Tracks plan status (active, inactive) for availability management. Provides methods to create new plans, retrieve plans by ID, list active plans, and manage plan lifecycle. Implements business logic for subscription validation and persistence. Enables flexible subscription tier configuration by admins.
- **File**: `backend/models/subscription_plan.py` (Line 6)
- **Database Collection**: `subscription_plans` in MongoDB
- **Key Fields**: `name`, `description`, `price`, `duration_days`, `ad_limit`, `plan_type`, `status`, `created_at`, `updated_at`
- **Plan Types**: `basic`, `premium`, `enterprise`
- **Key Methods**: `create_plan()`, `get_plan_by_id()`, `list_active_plans()`, `update_plan()`, `delete_plan()`

#### User
- **Purpose**: Core data model representing user accounts in the system with role-based access control. Stores basic user credentials including username (display name), email address, hashed password, and assigned role. Supports three role types: user (regular users), society (society administrators), and admin (system administrators). Tracks user verification status for email confirmation. Implements serialization for storage and API responses. Essential foundation for user authentication, authorization, and account management throughout the application.
- **File**: `backend/models/user.py` (Line 3)
- **Database Collection**: `users` in MongoDB
- **Key Fields**: `username`, `email`, `password_hash`, `role`, `created_at`, `updated_at`, `is_verified`
- **Role Types**: `user` (regular user), `society` (society admin), `admin` (system admin)
- **Key Methods**: `__init__()`, user serialization

#### UserActivity
- **Purpose**: Data model for tracking user engagement and activity history within the platform. Records various user actions including account activities, profile updates, advertisement submissions, reviews, and platform interactions. Stores activity metadata for detailed tracking and analysis. Each activity entry includes activity type, description, timestamp, and additional metadata. Supports activity history retrieval and filtering by user. Enables engagement analytics and user behavior analysis. Provides audit trail for user actions and platform usage patterns.
- **File**: `backend/models/user_profile.py` (Line 42)
- **Database Collection**: `user_activities` in MongoDB
- **Key Fields**: `user_id`, `activity_type`, `description`, `timestamp`, `metadata`, `created_at`
- **Activity Types**: login, profile_update, advertisement_create, review_create, society_register, etc.
- **Key Methods**: `to_dict()`, `from_dict()`

#### UserProfile
- **Purpose**: Comprehensive data model for detailed user profile information and identity verification. Stores extended user information including personal details (first name, last name, CNIC/national ID), contact information (phone, address), identification document images (CNIC front and back), and profile picture. Links to user account via user_id. Tracks verification status indicating whether user has completed identity verification process. Stores image URLs for profile picture and document photos. Maintains creation and update timestamps for audit trail. Provides serialization methods for database storage and API responses. Critical for user verification and detailed profile management.
- **File**: `backend/models/user_profile.py` (Line 4)
- **Database Collection**: `user_profiles` in MongoDB
- **Key Fields**: `user_id`, `cnic`, `first_name`, `last_name`, `phone`, `profile_image_url`, `cnic_front_url`, `cnic_back_url`, `address`, `is_verified`, `created_at`, `updated_at`
- **Address Structure**: Nested object with city, province, postal code, street address
- **Key Methods**: `to_dict()`, `from_dict()`, `validate()`

---

### Utility Classes (3 Classes)

#### EmailService
- **Purpose**: Comprehensive email verification service handling code generation, storage, and verification workflows. Generates secure 6-digit numeric verification codes for user email verification during registration and password reset flows. Creates verification code documents with automatic expiration (10 minutes default). Stores verification codes in MongoDB with TTL expiration. Generates secure random tokens for backward compatibility. Sends verification emails with code to user. Validates provided codes against stored codes and expiration. Marks codes as used to prevent reuse. Integrates with EmailVerification model for persistent storage with automatic cleanup.
- **File**: `backend/utils/email_service.py` (Line 15)
- **Key Responsibilities**:
  - Generate random 6-digit verification codes
  - Create and store verification codes in database
  - Send verification emails
  - Validate user-provided codes
  - Handle code expiration logic
  - Prevent code reuse
- **Key Methods**: `generate_verification_code()`, `generate_verification_token()`, `create_verification_code()`, `send_verification_email()`, `verify_code()`, `mark_code_used()`

#### FileUploadUtils
- **Purpose**: Utility class for validating and handling file uploads across the application. Defines allowed file types for different upload scenarios (images for profiles/plots, documents for CNIC/approvals). Validates file extensions before accepting uploads. Provides methods to check file extension against allowed types. Supports granular validation by file category (images, documents, all). Prevents malicious file uploads by enforcing strict extension whitelist. Used by plot and user profile controllers for safe file handling.
- **File**: `backend/utils/file_utils.py` (Line 6)
- **Allowed File Types**:
  - **Images**: `png`, `jpg`, `jpeg`, `gif`
  - **Documents**: `pdf`, `doc`, `docx`
  - **All**: Combination of images and documents
- **Key Methods**: `allowed_file()`, `validate_extension()`, `get_file_category()`
- **Usage**: Plot uploads, user profile documents, CNIC verification files

#### MongoMigrator
- **Purpose**: Database migration utility for transferring data from local MongoDB to MongoDB Atlas cloud cluster. Manages connections to both local and remote MongoDB instances. Retrieves collection list and document count from source database. Migrates individual collections from local to Atlas preserving document structure and data integrity. Handles connection errors and migration failures gracefully. Provides migration statistics including collection count, document count, and error tracking. Supports selective collection migration and verification of successful transfers. Essential for database infrastructure updates and cloud migration workflows.
- **File**: `backend/migrate_to_atlas.py` (Line 23)
- **Key Responsibilities**:
  - Connect to local MongoDB
  - Connect to MongoDB Atlas
  - List source collections
  - Migrate collections with error handling
  - Verify migration success
  - Track migration statistics
- **Key Methods**: `connect_local()`, `connect_atlas()`, `get_collections()`, `migrate_collection()`, `verify_migration()`, `get_migration_stats()`
- **Configuration**: Uses environment variables `LOCAL_MONGO_URI`, `MONGO_URI`, `LOCAL_DB_NAME`, `ATLAS_DB_NAME`

---

## FRONTEND - JAVASCRIPT CLASSES (6 Classes)

### API Service Classes (5 Classes)

#### AdvertisementAPI
- **Purpose**: Frontend service for managing advertisements from the client side. Provides complete CRUD operations for advertisements and plan-based management. Implements authenticated requests with JWT token from localStorage. Retrieves authentication headers for API calls. Handles advertisement creation with plan selection, featured images, and descriptions. Supports filtering active advertisements for public display. Manages advertisement updates and deletions with permission validation. Provides advertisement retrieval by society, status, and date range. Integrates with CacheService for response caching to reduce server load.
- **File**: `frontend/src/services/advertisementAPI.js` (Line 6)
- **Base URL**: `http://localhost:5000/api`
- **Authentication**: JWT token from localStorage
- **Key Responsibilities**:
  - Create advertisements with plan selection
  - Retrieve active advertisements
  - Filter advertisements by criteria
  - Update advertisement details
  - Delete advertisements
  - Get advertisement statistics
- **Key Methods**: `createAdvertisement()`, `getAdvertisements()`, `getActiveAdvertisements()`, `getAdvertisementById()`, `updateAdvertisement()`, `deleteAdvertisement()`, `getAdvertisementStats()`

#### AdvertisementPlanAPI
- **Purpose**: Frontend service for fetching and managing advertisement pricing plans. Retrieves all available advertisement plans with optional active-only filtering. Supports plan creation by admins with pricing and duration configuration. Enables plan updates to modify pricing and availability. Provides plan deletion for outdated plans. Retrieves individual plan details by ID. Handles plan status management (active/inactive). Implements authenticated requests for admin operations. Caches plan list to reduce server queries.
- **File**: `frontend/src/services/advertisementPlanAPI.js` (Line 4)
- **Base URL**: `http://localhost:5000/api`
- **Authentication**: JWT token from localStorage
- **Key Responsibilities**:
  - Retrieve all plans
  - Filter active plans
  - Create new plans (admin)
  - Update plan details
  - Delete plans
  - Get plan by ID
- **Key Methods**: `getAllPlans()`, `getActivePlans()`, `getPlanById()`, `createPlan()`, `updatePlan()`, `deletePlan()`

#### ReviewAPI
- **Purpose**: Frontend service for managing society reviews and ratings. Enables users to create new reviews with rating and comment for societies. Retrieves all reviews with pagination support. Filters reviews by society, user, or rating range. Handles review updates by original reviewers. Enables review deletion by original reviewers. Calculates average ratings and review statistics for societies. Implements authenticated requests for review operations. Caches review data to improve performance.
- **File**: `frontend/src/services/reviewAPI.js` (Line 6)
- **Base URL**: `http://localhost:5000/api`
- **Authentication**: JWT token from localStorage
- **Key Responsibilities**:
  - Create reviews for societies
  - Retrieve all reviews
  - Filter by society or user
  - Update user's own reviews
  - Delete reviews
  - Get society ratings
- **Key Methods**: `getAllReviews()`, `createReview()`, `getSocietyReviews()`, `updateReview()`, `deleteReview()`, `getAverageRating()`

#### SubscriptionAPI
- **Purpose**: Frontend service for managing subscription plans and user subscriptions. Retrieves all available subscription plans with optional status filtering. Enables users to subscribe to plans with automatic billing. Retrieves current user subscription status and details. Handles subscription renewals before expiration. Enables subscription cancellation. Provides subscription plan comparison functionality. Validates subscription limits during operations. Implements authenticated requests for user-specific operations. Caches plan data for efficient retrieval.
- **File**: `frontend/src/services/subscriptionAPI.js` (Line 4)
- **Base URL**: `http://localhost:5000/api`
- **Authentication**: JWT token from localStorage
- **Key Responsibilities**:
  - Retrieve subscription plans
  - Filter plans by status
  - Subscribe users to plans
  - Get user subscription
  - Renew subscriptions
  - Cancel subscriptions
  - Check ad limits
- **Key Methods**: `getAllPlans()`, `getPlanById()`, `subscribeUser()`, `getUserSubscription()`, `renewSubscription()`, `cancelSubscription()`, `checkAdLimit()`

#### UserAPI
- **Purpose**: Frontend service for comprehensive user data operations and profile management. Retrieves all users (admin only) with optional filtering. Fetches user statistics including total users, active users, and growth metrics. Retrieves individual user profiles by ID. Updates user status and account information. Retrieves user activity history and engagement logs. Handles authenticated requests with JWT token validation. Provides user data for admin dashboards and analytics.
- **File**: `frontend/src/services/userAPI.js` (Line 3)
- **Authentication**: JWT token from localStorage (baseApiService)
- **Key Responsibilities**:
  - Get all users
  - Retrieve user statistics
  - Get user by ID
  - Update user status
  - Get user activity
  - Get user profile details
- **Key Methods**: `getAllUsers()`, `getUserStats()`, `getUserById()`, `updateUserStatus()`, `getUserActivity()`, `updateUserProfile()`

---

### Utility Service Classes (1 Class)

#### CacheService
- **Purpose**: Client-side in-memory caching service for API responses to optimize frontend performance and reduce server load. Implements session-based caching that persists data during user session until page refresh. Prevents duplicate concurrent API calls by tracking in-flight requests and reusing their promises. Generates unique cache keys from endpoint URLs and parameters. Supports configurable Time-To-Live (TTL) for different endpoints. Tracks cache hits/misses for performance monitoring. Automatically expires cached entries when TTL expires. Configured to cache frequently accessed endpoints like active advertisements, reviews, society profiles, and plots. Provides transparent caching layer between API services and components.
- **File**: `frontend/src/services/cacheService.js` (Line 9)
- **Key Features**:
  - Session-based in-memory caching
  - Prevents duplicate concurrent requests
  - Configurable TTL per endpoint
  - Automatic cache expiration
  - Performance logging
  - Transparent to existing code
- **Cached Endpoints**: `/api/advertisements/active`, `/api/reviews`, `/api/society-profiles`, `/api/plots/society/`, `/api/advertisements`, `/api/users`, `/api/profile`
- **Key Methods**: `get()`, `set()`, `clear()`, `getCacheStatus()`, `clearCache()`, `generateCacheKey()`, `shouldCache()`, `getInFlight()`, `setInFlight()`
- **Cache Behavior**: TTL = null means cache until page refresh

---

## Architecture Overview

### Backend Architecture
- **Framework**: Flask (Python)
- **Database**: MongoDB (local and Atlas)
- **Authentication**: JWT (Flask-JWT-Extended)
- **Payment**: Stripe integration
- **Pattern**: MVC (Models, Controllers)

### Frontend Architecture
- **Framework**: JavaScript (Vanilla/Vue.js)
- **API Integration**: RESTful API with custom headers
- **Caching**: Client-side session cache
- **Base URL**: `http://localhost:5000/api`

---

## Key Features by Module

### User Management
- User registration and authentication
- Role-based access control (user/society/admin)
- User profile with CNIC verification
- Activity tracking and engagement metrics

### Society Management
- Society registration with approval workflow
- Society profile management
- Compliance rules by plot size
- Plot management with floor plan support

### Advertisement System
- Advertisement creation and management
- Plan-based pricing system
- Stripe payment integration
- Impression tracking

### Approval System
- Floor plan submission workflow
- Admin approval/rejection process
- Comments and feedback tracking

### Review System
- Society rating and review management
- User engagement tracking

### Subscription System
- Multiple subscription tiers (basic, premium, enterprise)
- Ad limit management
- Subscription duration tracking

---

## File Organization

```
backend/
├── ai/
│   └── floorplan_ai.py (TreeNode)
├── controllers/ (13 classes)
├── models/ (13 classes)
├── utils/
│   ├── email_service.py (EmailService)
│   ├── file_utils.py (FileUploadUtils)
│   └── ...
├── migrate_to_atlas.py (MongoMigrator)
└── app.py (Flask application)

frontend/
└── src/
    └── services/
        ├── advertisementAPI.js
        ├── advertisementPlanAPI.js
        ├── reviewAPI.js
        ├── subscriptionAPI.js
        ├── userAPI.js
        └── cacheService.js
```

---

**Last Updated**: May 17, 2026
**Project**: NextGenArchitect
