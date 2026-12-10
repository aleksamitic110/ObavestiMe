# Spec Delta

## Purpose
Lets citizens sign in without a password, choose the streets and services they care about, and connect delivery channels.

## ADDED Requirements

### Requirement: Magic-link sign-in
A user SHALL sign in by entering an email address and opening a single-use link sent to that address. The link SHALL expire after 15 minutes and stop working after its first use. Only a hash of the token SHALL be stored. A successful sign-in SHALL create a session held in an HttpOnly cookie. The response to a link request SHALL NOT reveal whether the email address already has an account.

#### Scenario: First sign-in creates account
- **WHEN** a new email address requests a link and the user opens it within 15 minutes
- **THEN** an account is created, the email channel is marked verified, and the user is signed in

#### Scenario: Reused link
- **WHEN** a link that has already been used is opened again
- **THEN** sign-in is refused and the user is offered a new link

### Requirement: Street subscriptions
A signed-in user SHALL be able to add, edit and remove subscriptions. A subscription is a gazetteer street (chosen through search that works in either script), an optional house number, and one or more service types. The user SHALL be able to subscribe to a whole settlement instead of a street.

#### Scenario: Search in either script
- **WHEN** the user types "karadj" or "карађ" in the street search
- **THEN** "Vožda Karađorđa" is offered

### Requirement: Channel linking
A user SHALL be able to link a Telegram account by opening a bot deep link that carries a single-use token, and SHALL be able to unlink any channel. Every email SHALL contain a one-click unsubscribe link.

#### Scenario: Link Telegram
- **WHEN** the user opens the deep link from their profile and presses start in the bot
- **THEN** the Telegram chat is linked to the account and the bot sends a confirmation

### Requirement: Account deletion
A user SHALL be able to delete their account. This removes their subscriptions, channel links and personal data.

#### Scenario: Delete account
- **WHEN** the user confirms account deletion
- **THEN** no further notifications are sent to them and their email address and chat id are no longer stored
