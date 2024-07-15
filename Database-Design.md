# Database Design Document

![ER Diagram](https://drive.google.com/uc?export=view&id=1gM9WfenRPH-R6k4KzvIVzKH-nuJNfHJ5)

## Tables
(The following is based on the entity-relationship database model. The actual implementation will use the hierarchical model as per the structure of firebase databases.)

### Story Elements and Relationships
#### Story Elements
This stores the elements of the story created by the user and may include characters, settings, events, etc. 

| Attribute | Data Type |
|-----------|-----------|
| `element_id` (pk) | `INT AUTO_INCREMENT` |
| `user_id` (fk) | `INT` |
| `template_id` (fk) | `INT` |
| `folder_id` (fk) | `INT` |
| `element_name` | `VARCHAR(255)` |
| `element_type` | `VARCHAR(50)` |
| `description` | `TEXT` |
| `created_at` | `TIMESTAMP` |
| `updated_at` | `TIMESTAMP` |

#### Relationships
This stores the relationships between elements.

| Attribute | Data Type |
|-----------|-----------|
| `relationship_id` (pk) | `INT AUTO_INCREMENT` |
| `element_id_1` | `INT` |
| `element_id_2` | `INT` |
| `relationship_type` | `VARCHAR(50)` |
| `created_at` | `TIMESTAMP` |
| `updated_at` | `TIMESTAMP` |

#### Templates
This table will store the templates that can be used for creating story elements.

| Attribute | Data Type |
|-----------|-----------|
| `template_id` (pk) | `INT_AUTO_INCREMENT` |
| `template_name` | `VARCHAR(255)` |
| `template_type` | `VARCHAR(50)` |
| `template_structure` | `JSON` |
| `created_at` | `TIMESTAMP` |
| `updated_at` | `TIMESTAMP` |

### Goals and Progress Tracking
#### Goals
This table will store the goals created by the user.

| Attribute | Data Type |
|-----------|-----------|
| `goal_id` (pk) | `INT_AUTO_INCREMENT` |
| `user_id` (fk) | `INT` |
| `goal_description` | `TEXT` |
| `start_date` | `DATE` |
| `end_date` | `DATE` |
| `created_at` | `TIMESTAMP` |
| `updated_at` | `TIMESTAMP` |

#### Progress
The user's progress towards their goal.

| Attribute | Data Type |
|-----------|-----------|
| `progress_id` (pk) | `INT AUTO_INCREMENT` |
| `goal_id` (fk) | `INT` |
| `progress_percentage` | `INT` |
| `created_at` | `TIMESTAMP` |
| `updated_at` | `TIMESTAMP` |

#### Achievements
The user's achievements and rewards.

| Attribute | Data Type |
|-----------|-----------|
| `achievement_id` (pk) | `INT AUTO_INCREMENT` |
| `achievement_name` | `VARCHAR(255)` |
| `achievement_description` | `TEXT` |
| `created_at` | `TIMESTAMP` |
| `updated_at` | `TIMESTAMP` |

### Content and Feedback Sharing
#### Content
The unstructured content developed by the user. This content can be nested.

| Attribute | Data Type |
|-----------|-----------|
| `content_id` (pk) | `INT AUTO_INCREMENT` |
| `user_id` (fk) | `INT` |
| `template_id` (fk) | `INT` |
| `parent_content_id` (fk) | `INT` |
| `content_title` | `VARCHAR(255)` |
| `content_body` | `TEXT` |
| `is_public` | `BOOLEAN` |
| `content_type` | `VARCHAR(50)` |
| `created_at` | `TIMESTAMP` |
| `updated_at` | `TIMESTAMP` |

#### Feedback

| Attribute | Data Type |
|-----------|-----------|
| `feedback_id` (pk) | `INT AUTO_INCREMENT` |
| `content_id` (fk) | `INT` |
| `user_id` (fk) | `INT` |
| `feedback_body` | `TEXT` |
| `highlight_start` | `INT |
| `highlight_end` | `INT |
| `highlighted_length` | `INT` |
| `feedback_date` | `DATE` |
| `created_at` | `TIMESTAMP` |

### Book Recommendations
A dataset of collections, books and book reviews from goodreads, as per [this dataset on kaggle](https://www.kaggle.com/code/waterlock/book-recommendation-system-and-eda?select=books.db).

#### Books
Collections of books on goodreads. See the linked dataset for details.

| Attribute | Data Type |
|-----------|-----------|
| `book_ids` (pk) | `TEXT` |
| `title` | `TEXT` |
| `total_books_in_collection` | `INT` |
| `total_votes_for_collection` | `INT` |

#### Book Details
Additional details of the books in the collections. See the linked dataset for details.

| Attribute | Data Type |
|-----------|-----------|
| `book_id` (pk) | `TEXT` |
| `cover_image_uri` | `TEXT` |
| `book_title` | `TEXT` |
| `book_details` | `TEXT` |
| `format` | `TEXT` |
| `publication_info` | `TEXT` |
| `authorlink` | `TEXT` |
| `author` | `TEXT` |
| `num_pages` | `TEXT` |

#### Book Reviews
Reviews for books in collections. See the linked dataset for details.

| Attribute | Data Type |
|-----------|-----------|
| `book_id` (pk)(fk) | `TEXT` |
| `reviewer_id` | `TEXT` |
| `reviewer_name` | `TEXT` |
| `likes_on_review` | `TEXT` |
| `review_content` | `TEXT` |
| `reviewer_followers` | `TEXT` |

### Organization and Structure

#### Folders

Folders created by the user to store story elements.

| Attribute | Data Type |
|-----------|-----------|
| `folder_id` (pk) | `INT AUTO_INCREMENT` |
| `user_id` (fk) | `INT` |
| `parent_folder_id` (fk) | `INT` |
| `folder_name` | `VARCHAR(255)` |
| `created_at` | `TIMESTAMP` |
| `updated_at` | `TIMESTAMP` |

### Users and User Profiles
#### Users
The users` profile data.

| Attribute | Data Type |
|-----------|-----------|
| `user_id` (pk) | `INT AUTO_INCREMENT` |
| `username` | `VARCHAR(255)` |
| `email` | `VARCHAR(255)` |
| `bio` | `TEXT` |
| `is_public` | `BOOLEAN` |
| `show_email` | `BOOLEAN` |
| `created_at` | `TIMESTAMP` |
| `updated_at` | `TIMESTAMP` |

#### User Achievements
Achievements that the user has reached.

| Attribute | Data Type |
|-----------|-----------|
| `user_achievement_id` (pk) | `INT AUTO_INCREMENT` |
| `user_id` (fk) | `INT` |
| `achievement_id` (fk) | `INT` |
| `date_achieved` | `DATE` |
| `created_at` | `TIMESTAMP` |
| `updated_at` | `TIMESTAMP` |

#### Selected Content

Structured on unstructured content selected by the user for display on their profile.

| Attribute | Data Type |
|-----------|-----------|
| `selected_content_id` (pk) | `INT AUTO_INCREMENT` |
| `user_id` (fk) | `INT` |
| `content_id` (fk) | `INT` |
| `element_id` (fk) | `INT |
| `created_at` | `TIMESTAMP` |
| `updated_at` | `TIMESTAMP` |

### Conversation History (Chatbot)
#### Conversations
The conversations between the user and the chatbot.

| Attribute | Data Type |
|-----------|-----------|
| `conversation_id` (pk) | `INT AUTO_INCREMENT` |
| `user_id` (fk) | `INT` |
| `chatbot_id` | `INT` |
| `conversation_date` | `DATE` |
| `created_at` | `TIMESTAMP` |
| `updated_at` | `TIMESTAMP` |

#### Messages
The messages in each conversation.

| Attribute | Data Type |
|-----------|-----------|
| `message_id` (pk) | `INT AUTO_INCREMENT` |
| `conversation_id` (fk) | `INT` |
| `sender` | `VARCHAR(50)` |
| `message_content` | `TEXT` |
| `timestamp` | `TIMESTAMP` |











