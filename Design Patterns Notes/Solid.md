
**Single Responsibility Principle**

A class should do only one thing. In other words a class should have only one reason to change. If not it becomes coupled with classes it has no real connection with and becomes harder to maintain. This makes it easier to navigate for developers and increase reusability as well.

**Open Closed Principle**

An entity once implemented and tested should be open for extensions but closed for modifications. This principle doesn't prevent you from fixing bugs or changing implementation details within a class. Rather, it means that when **adding new functionality or behaviour variants**, you shouldn't need to modify existing, tested code. Instead, you should extend through new implementations. This means developer should not have to modify existing functionality to add a new one. Instead it should be an extension. Consider below example.
```
export class PaymentProcessor {

	processPayment(type: string, amount: number) {
		if (type === "stripe") {
			// stripe payment processing logic
		} else if (type === "paypal") {
			// paypal payment processing logic
		}
	}
}
```
In the above example, every time we need to add a new payment method, we need to modify this class which might break the existing implementation as well.
```
interface IPaymentGateway {
	processPayment(amount: number): boolean;
}

export class Stripe implements IPaymentGateway {
	processPayment(amount: number): boolean {
		// payment logic
		return true;
	}
}

export class Paypal implements IPaymentGateway {
	processPayment(amount: number): boolean {
		// payment logic
		return true;
	}
}

export class PaymentProcessor {
	constructor(private paymentGateway: IPaymentGateway) {}

	processPayment(amount: number) {
		this.paymentGateway.processPayment(amount);
	}
}
```
Above is the fixed version of the first implementation. Now in here once the payment processor is implemented there is no need to modify it to add a new payment gateway. A new class can be created using the `IPaymentGateway` interface and payment processor can handle the new payment gateway without any changes.
This results in reduced risk of introducing bugs to existing logic. It also improves version control workflows since new implementations go in separate files, making code reviews cleaner and reducing merge conflicts

**Liskov Substitution Principle** 

This theory says if an object S is the super class of T, then any occurrence of T objects can be replaced by objects of S. Simply any occurrence of a child class can be replaced by its parent class. At first this sounds like we are talking about polymorphism here. You have an abstract parent class and this abstract parent class created the contract for the child classes to follow, and then once the implementation is completed based on the parent class variables you can just pass any child class object and it will work since all parent class abstract methods are overridden and implemented. But actually there is more to this. For Liskov Substitution principle to be implemented in your code subclasses should maintain behavioural contract of their super classes. There are some key constraints the code should follow to make sure the superclass contract is preserved. 
1. Preconditions cannot be strengthened - Any condition that is required by the parent cannot be further strengthened by the child class. 

```
abstract class DocumentStorage {
	abstract store(document: Document): Promise<string>;
}

class FileSystemStorage extends DocumentStorage {
	async store(document: Document): Promise<string> {
		// Accepts any document
		const id = uuidv4();
		await fs.writeFile(`/storage/${id}`, document.content);
		return id;
	}
}

class S3Storage extends DocumentStorage {
	async store(document: Document): Promise<string> {
		// VIOLATION: Adds NEW requirement parent doesn't have
		if (document.size > 5 * 1024 * 1024 * 1024) {
			throw new Error("Document too large for S3");
		}
		// ... store logic
	}
}

// Client breaks
async function backup(storage: DocumentStorage, doc: Document) {
	// Works with FileSystem, FAILS with S3 for large files
	await storage.store(doc);
}
```
Consider the above code sample. In here the parent does not restrict any file sizes. But S3 storage is limiting the file size breaking the constraint of not strengthening pre conditions. 
```
abstract class DocumentStorage {
	abstract getCapabilities(): {
		maxDocumentSize: number | null; // null = unlimited
	};
	
	abstract store(document: Document): Promise<string>;
	
	canStore(document: Document): boolean {
		const maxSize = this.getCapabilities().maxDocumentSize;
		return maxSize === null || document.size <= maxSize;
	}
}

class S3Storage extends DocumentStorage {
	getCapabilities() {
		return { maxDocumentSize: 5 * 1024 * 1024 * 1024 };
	}
	
	async store(document: Document): Promise<string> {
		// Now it's not a NEW requirement - it's enforcing declared limit
		if (!this.canStore(document)) {
			throw new DocumentTooLargeException();
		}
		// ... store logic
	}
}

// Client checks first
async function backup(storage: DocumentStorage, doc: Document) {
	if (!storage.canStore(doc)) {
		console.log("Document too large for this storage");
		return;
	}
	await storage.store(doc);
}
```
Looking at the second implementation, it is explicit about the storage restrictions a child class might have. All child classes are implemented keeping this in mind and therefore any implementation which the client has can easily switch between child classes without breaking.

2. Postconditions cannot be weakened -  What is promised by the parent must be delivered by the child class as well
```
abstract class DocumentStorage {
	/**
	 * Delete document
	 * @returns true if deleted
	 * CONTRACT: After returning true, document must be gone
	 */
	abstract delete(id: string): Promise<boolean>;
}

class FileSystemStorage extends DocumentStorage {
	async delete(id: string): Promise<boolean> {
		await fs.unlink(`/storage/${id}`);
		return true;
		// POSTCONDITION: Document immediately gone
	}
}

class S3Storage extends DocumentStorage {
	async delete(id: string): Promise<boolean> {
		await this.s3Client.deleteObject({ Bucket: 'mybucket', Key: id });
		return true; // VIOLATION: Document might still be retrievable!
		// S3 has eventual consistency - takes ~1 second to propagate
	}
}

// Client breaks
async function deleteAndVerify(storage: DocumentStorage, id: string) {
	const deleted = await storage.delete(id);
	
	if (deleted) {
		// Parent promises document is gone
		const doc = await storage.retrieve(id); // Still works with S3!
		console.assert(doc === null, "Should be deleted");
	}
}
```
Consider the above example. The contract of the delete function is for the file to be immediately gone once deleted and return true if the file is successfully deleted. But in S3 storage even though the function return true due to eventual consistency, file might be accessible for some time. This breaks the constraint of not weakening post conditions. 
```
interface DeletionResult {
	success: boolean;
	immediatelyConsistent: boolean; // Be honest about timing
	estimatedPropagationTime?: number; // milliseconds
}

abstract class DocumentStorage {
	abstract delete(id: string): Promise<DeletionResult>;
}

class FileSystemStorage extends DocumentStorage {
	async delete(id: string): Promise<DeletionResult> {
		await fs.unlink(`/storage/${id}`);
		return {
			success: true,
			immediatelyConsistent: true // Honest: immediate
		};
	}
}

class S3Storage extends DocumentStorage {
	async delete(id: string): Promise<DeletionResult> {
		await this.s3Client.deleteObject({ Bucket: 'mybucket', Key: id });
		return {
			success: true,
			immediatelyConsistent: false, // Honest: eventual
			estimatedPropagationTime: 1000
		};
	}
}

// Client handles both correctly
async function deleteAndVerify(storage: DocumentStorage, id: string) {
	const result = await storage.delete(id);
	
	if (result.success) {
		// Wait if needed
		if (!result.immediatelyConsistent && result.estimatedPropagationTime) {
			await sleep(result.estimatedPropagationTime);
		}
		
		const doc = await storage.retrieve(id);
		console.assert(doc === null, "Should be deleted");
	}
}
```
In the above implementation again it is explicit about the state of the operation. Instead of just returning true now it returns the state of the operations with all the required data to support the implementation.

3. Invariants must be preserved - Invariants are conditions in an application that must always remain true. As an example balance variable in a banking system should never be a negative value. Any invariants like this must be preserved by the subclass as well.
```
abstract class DocumentStorage {
	// INVARIANT: IDs are portable across all storage types
	abstract store(document: Document): Promise<string>;
	abstract retrieve(id: string): Promise<Document>;
}

class FileSystemStorage extends DocumentStorage {
	async store(document: Document): Promise<string> {
		const id = uuidv4(); // "550e8400-e29b-41d4-a716-446655440000"
		await fs.writeFile(`/storage/${id}`, document.content);
		return id;
	}
	
	async retrieve(id: string): Promise<Document> {
		// Expects UUID format
		const content = await fs.readFile(`/storage/${id}`);
		return new Document(content);
	}
}

class DatabaseStorage extends DocumentStorage {
	async store(document: Document): Promise<string> {
		const result = await db.query('INSERT INTO docs ...');
		return result.insertId.toString(); // VIOLATION: Returns "12345"
		// Breaks invariant: incompatible ID format
	}
	
	async retrieve(id: string): Promise<Document> {
		// VIOLATION: Only accepts numeric IDs
		if (!/^\d+$/.test(id)) {
			throw new Error("Only numeric IDs supported");
		}
		// ...
	}
}

// Client breaks
async function migrate(source: DocumentStorage, target: DocumentStorage, doc: Document) {
	const id = await source.store(doc); // UUID from FileSystem
	await target.retrieve(id); // FAILS with DatabaseStorage!
}
```
In here except for the DatabaseStorage everything else is using UUIDs. Id being a UUID is an invariant of the application. This might feel like this shouldn't be a problem, ids are generated inside and it is following the type constraints. But when multiple storage implementations are used together (like in migration scenarios), IDs generated by one storage must be compatible with all others. In such cases database storage fails and application comes to an inconsistent state. 
```
abstract class DocumentStorage {
	abstract store(document: Document): Promise<string>;
	abstract retrieve(id: string): Promise<Document>;
	abstract isValidId(id: string): boolean; // Make format explicit
}

class FileSystemStorage extends DocumentStorage {
	async store(document: Document): Promise<string> {
		const id = uuidv4();
		await fs.writeFile(`/storage/${id}`, document.content);
		return id;
	}
	
	isValidId(id: string): boolean {
		return /^[0-9a-f-]{36}$/.test(id); // UUID format
	}
}

class DatabaseStorage extends DocumentStorage {
	async store(document: Document): Promise<string> {
		const id = uuidv4(); // Use UUID, not auto-increment!
		await db.query('INSERT INTO docs (id, content) VALUES (?, ?)', [id, doc.content]);
		return id;
	}
	
	async retrieve(id: string): Promise<Document> {
		if (!this.isValidId(id)) {
			throw new InvalidIdException();
		}
		// Now accepts UUIDs from any storage
		const result = await db.query('SELECT * FROM docs WHERE id = ?', [id]);
		// ...
	}
	
	isValidId(id: string): boolean {
		return /^[0-9a-f-]{36}$/.test(id); // Same as FileSystem
	}
}

// Client works
async function migrate(source: DocumentStorage, target: DocumentStorage, doc: Document) {
	const id = await source.store(doc);
	
	if (!target.isValidId(id)) {
		throw new Error("ID format incompatible");
	}
	
	await target.retrieve(id); // Works!
}
```
Now in the above code sample all classes are adhering to the invariant of the IDs being UUIDs and implements the necessary restrictions and validations.

4. History constraints - Subclass should not allow any changes which the parent class did not allow
```
type StorageState = 'ready' | 'readonly' | 'maintenance';

abstract class DocumentStorage {
	protected state: StorageState = 'ready';
	
	// INVARIANT: State transitions only: ready → readonly → maintenance
	// Cannot go backwards (security/safety)
	
	abstract store(document: Document): Promise<string>;
	abstract setReadOnly(): void;
}

class FileSystemStorage extends DocumentStorage {
	setReadOnly(): void {
		if (this.state === 'ready') {
			this.state = 'readonly';
			// Valid transition: ready → readonly
		}
	}
	
	async store(document: Document): Promise<string> {
		if (this.state !== 'ready') {
			throw new Error("Storage is readonly");
		}
		// ... store logic
	}
}

class DatabaseStorage extends DocumentStorage {
	setReadOnly(): void {
		this.state = 'readonly';
	}
	
	async store(document: Document): Promise<string> {
		// VIOLATION: Temporarily goes back to 'ready' for admin users
		if (this.isAdminUser()) {
			const oldState = this.state;
			this.state = 'ready'; // Illegal: readonly → ready
			const id = await this.actualStore(document);
			this.state = oldState;
			return id;
		}
		
		if (this.state !== 'ready') {
			throw new Error("Storage is readonly");
		}
		// ...
	}
}

// Client breaks
async function lockAndVerify(storage: DocumentStorage, doc: Document) {
	storage.setReadOnly();
	
	// Parent guarantees: once readonly, stays readonly
	try {
		await storage.store(doc);
		throw new Error("Should reject writes"); // FAILS with Database!
	} catch (e) {
		console.log("Correctly rejected write");
	}
}
```
In the above example when storage is set to read only by parent it expected to be just read only. But the child class has a condition which enables admins to still write to the database. Therefore with the parent implementation this is changing the history of the state of the application. Though this works with the DatabaseStorage the same might not work with other child classes leading to inconsistent behaviours. Therefore this needs to be fixed with explicit behaviours and conditions so that any child class which has the ability have this admin override can implement it. We need to make the changing behaviour explicit rather than something hidden in a child class leading to surprises.
```
abstract class DocumentStorage {
	protected state: StorageState = 'ready';
	
	abstract getCapabilities(): {
		supportsAdminOverride: boolean; // Declare exception
	};
	
	abstract store(document: Document): Promise<string>;
	abstract setReadOnly(): void;
}

class FileSystemStorage extends DocumentStorage {
	getCapabilities() {
		return { supportsAdminOverride: false };
	}
	
	setReadOnly(): void {
		this.state = 'readonly'; // Permanent
	}
	
	async store(document: Document): Promise<string> {
		if (this.state !== 'ready') {
			throw new Error("Storage is readonly");
		}
		// ...
	}
}

class DatabaseStorage extends DocumentStorage {
	getCapabilities() {
		return { supportsAdminOverride: true }; // Honest about behavior
	}
	
	setReadOnly(): void {
		this.state = 'readonly';
	}
	
	async store(document: Document): Promise<string> {
		// Explicitly allowed by capabilities
		if (this.isAdminUser() && this.getCapabilities().supportsAdminOverride) {
			return await this.actualStore(document);
		}
		
		if (this.state !== 'ready') {
			throw new Error("Storage is readonly");
		}
		// ...
	}
}

// Client adapts
async function lockAndVerify(storage: DocumentStorage, doc: Document) {
	const caps = storage.getCapabilities();
	storage.setReadOnly();
	
	try {
		await storage.store(doc);
		
		if (caps.supportsAdminOverride) {
			console.log("Admin override allowed");
		} else {
			throw new Error("Should reject writes");
		}
	} catch (e) {
		console.log("Correctly rejected write");
	}
}
```
In this version, as we discussed it is explicit about the override condition. And does not violate the constraint by child class allowing changes which parent class did not.

Additionally there are few other constraints which might not be used a lot while working. But its good keep the following in mind as well.
- Child class should not throw any **new types of** exceptions which the parent class did not declare. It should throw exactly what the parent class specifies or a subset of those exceptions
- Child class should not have significantly worse performance characteristics, particularly no changes to algorithmic complexity (Big O)
- Don't add any unexpected side effects

**Interface Segregation Principle**

Clients should not be forced to depend on interfaces they don't use.

```
// One massive interface for all cloud storage
interface CloudStorage {
	// File operations
	upload(file: File, path: string): Promise<string>;
	download(fileId: string): Promise<File>;
	delete(fileId: string): Promise<void>;
	
	// Folder operations
	createFolder(name: string): Promise<string>;
	listFolder(folderId: string): Promise<FileInfo[]>;
	
	// Sharing & permissions
	shareFile(fileId: string, email: string): Promise<string>;
	revokeAccess(fileId: string, email: string): Promise<void>;
	setPublic(fileId: string): Promise<string>;
	
	// Collaboration features
	addComment(fileId: string, comment: string): Promise<void>;
	getComments(fileId: string): Promise<Comment[]>;
	trackChanges(fileId: string): Promise<Change[]>;
	
	// Version control
	getVersions(fileId: string): Promise<Version[]>;
	restoreVersion(fileId: string, versionId: string): Promise<void>;
	
	// Real-time collaboration
	subscribeToChanges(fileId: string, callback: Function): void;
	unsubscribe(fileId: string): void;
}

// AWS S3 - Object storage, NO collaboration features
class S3Storage implements CloudStorage {
	// Basic operations work fine
	async upload(file: File, path: string): Promise<string> {
		return await s3.putObject({ Bucket: 'my-bucket', Key: path, Body: file });
	}
	
	async download(fileId: string): Promise<File> {
		return await s3.getObject({ Bucket: 'my-bucket', Key: fileId });
	}
	
	async delete(fileId: string): Promise<void> {
		await s3.deleteObject({ Bucket: 'my-bucket', Key: fileId });
	}
	
	async createFolder(name: string): Promise<string> {
		return name + '/'; // S3 doesn't have real folders
	}
	
	async listFolder(folderId: string): Promise<FileInfo[]> {
		return await s3.listObjects({ Bucket: 'my-bucket', Prefix: folderId });
	}
	
	// S3 has no built-in sharing
	async shareFile(fileId: string, email: string): Promise<string> {
		throw new Error("S3 doesn't support sharing by email");
	}
	
	async revokeAccess(fileId: string, email: string): Promise<void> {
		throw new Error("S3 doesn't support email-based access");
	}
	
	async setPublic(fileId: string): Promise<string> {
		// This works, but different from Google Drive
		await s3.putObjectAcl({ Bucket: 'my-bucket', Key: fileId, ACL: 'public-read' });
		return `https://my-bucket.s3.amazonaws.com/${fileId}`;
	}
	
	// S3 has NO collaboration features
	async addComment(fileId: string, comment: string): Promise<void> {
		throw new Error("S3 doesn't support comments");
	}
	
	async getComments(fileId: string): Promise<Comment[]> {
		throw new Error("S3 doesn't support comments");
	}
	
	async trackChanges(fileId: string): Promise<Change[]> {
		throw new Error("S3 doesn't track document changes");
	}
	
	// S3 has versioning, but different API
	async getVersions(fileId: string): Promise<Version[]> {
		return await s3.listObjectVersions({ Bucket: 'my-bucket', Key: fileId });
	}
	
	async restoreVersion(fileId: string, versionId: string): Promise<void> {
		// Complex S3-specific restore logic
	}
	
	// S3 has NO real-time features
	subscribeToChanges(fileId: string, callback: Function): void {
		throw new Error("S3 doesn't support real-time subscriptions");
	}
	
	unsubscribe(fileId: string): void {
		throw new Error("S3 doesn't support real-time subscriptions");
	}
}

// Google Drive - Full featured, but forced to implement everything
class GoogleDriveStorage implements CloudStorage {
	// ... all 16 methods must be implemented
	// Even though some might not be needed by all clients
}

// Client breaks at runtime
async function backupFiles(storage: CloudStorage, files: File[]) {
	for (const file of files) {
		const fileId = await storage.upload(file, file.name);
		
		// This works with Google Drive but CRASHES with S3!
		await storage.addComment(fileId, "Backed up successfully");
	}
}
```
If you look at the above CloudStorage example, s3 does not support all of the functions. Even if we take a different storage provide probably this would be the case even if consider a different storage service. The client has no way to know which functions are implemented and which are not which will lead to runtime errors. Therefore a class should only implement interfaces it depends on.

```
// Core interface - ALL providers support this
interface FileStorage {
	upload(file: File, path: string): Promise<string>;
	download(fileId: string): Promise<File>;
	delete(fileId: string): Promise<void>;
	list(path: string): Promise<FileInfo[]>;
}

// Optional: Sharing capabilities (Google Drive, Dropbox)
interface Shareable {
	shareWithUser(fileId: string, email: string, permission: 'view' | 'edit'): Promise<void>;
	revokeAccess(fileId: string, email: string): Promise<void>;
	generatePublicLink(fileId: string): Promise<string>;
}

// Optional: Collaboration features (Google Drive, Office 365)
interface Collaborative {
	addComment(fileId: string, text: string): Promise<Comment>;
	getComments(fileId: string): Promise<Comment[]>;
	deleteComment(commentId: string): Promise<void>;
}

// Optional: Version control (S3, Dropbox, Google Drive)
interface Versionable {
	listVersions(fileId: string): Promise<Version[]>;
	restoreVersion(fileId: string, versionId: string): Promise<void>;
	deleteVersion(fileId: string, versionId: string): Promise<void>;
}

// Optional: Real-time updates (Google Drive, Dropbox)
interface RealtimeSync {
	subscribe(fileId: string, callback: (change: Change) => void): Subscription;
	unsubscribe(subscription: Subscription): void;
}

// S3 - Only implements what it actually supports
class S3Storage implements FileStorage, Versionable {
	async upload(file: File, path: string): Promise<string> {
		return await s3.putObject({ Bucket: 'my-bucket', Key: path, Body: file });
	}
	
	async download(fileId: string): Promise<File> {
		return await s3.getObject({ Bucket: 'my-bucket', Key: fileId });
	}
	
	async delete(fileId: string): Promise<void> {
		await s3.deleteObject({ Bucket: 'my-bucket', Key: fileId });
	}
	
	async list(path: string): Promise<FileInfo[]> {
		return await s3.listObjects({ Bucket: 'my-bucket', Prefix: path });
	}
	
	// S3 supports versioning
	async listVersions(fileId: string): Promise<Version[]> {
		return await s3.listObjectVersions({ Bucket: 'my-bucket', Key: fileId });
	}
	
	async restoreVersion(fileId: string, versionId: string): Promise<void> {
		await s3.copyObject({
			Bucket: 'my-bucket',
			CopySource: `my-bucket/${fileId}?versionId=${versionId}`,
			Key: fileId
		});
	}
	
	async deleteVersion(fileId: string, versionId: string): Promise<void> {
		await s3.deleteObject({ Bucket: 'my-bucket', Key: fileId, VersionId: versionId });
	}
	
	// No collaboration methods - type system prevents misuse!
}

// Google Drive - Implements all interfaces
class GoogleDriveStorage implements FileStorage, Shareable, Collaborative, Versionable, RealtimeSync {
	async upload(file: File, path: string): Promise<string> {
		return await drive.files.create({ name: file.name, media: file });
	}
	
	async download(fileId: string): Promise<File> {
		return await drive.files.get({ fileId, alt: 'media' });
	}
	
	async delete(fileId: string): Promise<void> {
		await drive.files.delete({ fileId });
	}
	
	async list(path: string): Promise<FileInfo[]> {
		return await drive.files.list({ q: `'${path}' in parents` });
	}
	
	// Sharing features
	async shareWithUser(fileId: string, email: string, permission: 'view' | 'edit'): Promise<void> {
		await drive.permissions.create({
			fileId,
			requestBody: { type: 'user', emailAddress: email, role: permission === 'edit' ? 'writer' : 'reader' }
		});
	}
	
	async revokeAccess(fileId: string, email: string): Promise<void> {
		const permissions = await drive.permissions.list({ fileId });
		const permission = permissions.find(p => p.emailAddress === email);
		if (permission) {
			await drive.permissions.delete({ fileId, permissionId: permission.id });
		}
	}
	
	async generatePublicLink(fileId: string): Promise<string> {
		await drive.permissions.create({
			fileId,
			requestBody: { type: 'anyone', role: 'reader' }
		});
		return `https://drive.google.com/file/d/${fileId}/view`;
	}
	
	// Collaboration features
	async addComment(fileId: string, text: string): Promise<Comment> {
		return await drive.comments.create({ fileId, requestBody: { content: text } });
	}
	
	async getComments(fileId: string): Promise<Comment[]> {
		return await drive.comments.list({ fileId });
	}
	
	async deleteComment(commentId: string): Promise<void> {
		await drive.comments.delete({ commentId });
	}
	
	// Versioning
	async listVersions(fileId: string): Promise<Version[]> {
		return await drive.revisions.list({ fileId });
	}
	
	async restoreVersion(fileId: string, versionId: string): Promise<void> {
		await drive.revisions.update({ fileId, revisionId: versionId, requestBody: { keepForever: true } });
	}
	
	async deleteVersion(fileId: string, versionId: string): Promise<void> {
		await drive.revisions.delete({ fileId, revisionId: versionId });
	}
	
	// Real-time sync
	subscribe(fileId: string, callback: (change: Change) => void): Subscription {
		return drive.changes.watch({ fileId }, callback);
	}
	
	unsubscribe(subscription: Subscription): void {
		drive.changes.stop(subscription);
	}
}

// Dropbox - Implements subset of features
class DropboxStorage implements FileStorage, Shareable, RealtimeSync {
	// Implements basic file operations + sharing + real-time
	// No collaboration (comments) or versioning in basic API
	
	async upload(file: File, path: string): Promise<string> { /* ... */ }
	async download(fileId: string): Promise<File> { /* ... */ }
	async delete(fileId: string): Promise<void> { /* ... */ }
	async list(path: string): Promise<FileInfo[]> { /* ... */ }
	
	async shareWithUser(fileId: string, email: string, permission: 'view' | 'edit'): Promise<void> { /* ... */ }
	async revokeAccess(fileId: string, email: string): Promise<void> { /* ... */ }
	async generatePublicLink(fileId: string): Promise<string> { /* ... */ }
	
	subscribe(fileId: string, callback: (change: Change) => void): Subscription { /* ... */ }
	unsubscribe(subscription: Subscription): void { /* ... */ }
}

// Now client code is type-safe and explicit

// Basic backup - works with ANY storage
async function backupFiles(storage: FileStorage, files: File[]) {
	for (const file of files) {
		await storage.upload(file, `backup/${file.name}`);
	}
}

// Sharing files - only works with storage that supports sharing
async function shareWithTeam(storage: FileStorage & Shareable, fileId: string, team: string[]) {
	for (const email of team) {
		await storage.shareWithUser(fileId, email, 'view');
	}
}

// Collaboration - only works with collaborative storage
async function addReviewComment(storage: Collaborative, fileId: string, comment: string) {
	await storage.addComment(fileId, comment);
}

// Version management - only works with versioned storage
async function rollbackFile(storage: Versionable, fileId: string) {
	const versions = await storage.listVersions(fileId);
	if (versions.length > 1) {
		await storage.restoreVersion(fileId, versions[1].id); // Restore previous version
	}
}

// Usage - Type system prevents errors at compile time
const s3 = new S3Storage();
const drive = new GoogleDriveStorage();
const dropbox = new DropboxStorage();

// All work - they all implement FileStorage
await backupFiles(s3, files);
await backupFiles(drive, files);
await backupFiles(dropbox, files);

// Works with Drive and Dropbox, but not S3
await shareWithTeam(drive, 'file123', ['user@example.com']);
await shareWithTeam(dropbox, 'file456', ['user@example.com']);
await shareWithTeam(s3, 'file789', ['user@example.com']); // ❌ Compile error!

// Works only with Drive
await addReviewComment(drive, 'file123', 'Looks good!');
await addReviewComment(s3, 'file789', 'Approved'); // ❌ Compile error!
await addReviewComment(dropbox, 'file456', 'LGTM'); // ❌ Compile error!

// Works with S3 and Drive
await rollbackFile(s3, 'file789');
await rollbackFile(drive, 'file123');
await rollbackFile(dropbox, 'file456'); // ❌ Compile error!
```
As shown in the above example when these interfaces are split into multiple smaller interfaces it helps the client to know which functionality is available during the compile time itself. Furthermore actual implementations are much clear and smaller.

**Dependency Inversion Principle**

Depend on interfaces/abstractions, not concrete implementations. This allows flexibility, easier testing, and decoupling.

High level modules should not depend on low level modules and both should depend on abstractions. Furthermore abstractions should not depend on details, details should depend on abstractions.

High-level modules - Business logic, use cases (e.g., OrderService, CheckoutService)
Low-level modules -  Technical details, implementations (e.g., StripePaymentProcessor, MySQLDatabase)

Let's break this down. High level modules should not be depending on low level concrete modules, instead should depend on abstractions. Consider the below example.
```
// Low-level module - concrete implementation
class StripePaymentProcessor {
	processPayment(amount: number, token: string): boolean {
		console.log(`Processing $${amount} via Stripe with token ${token}`);
		// Stripe-specific API calls
		const charge = stripe.charges.create({
			amount: amount * 100,
			currency: 'usd',
			source: token
		});
		return charge.status === 'succeeded';
	}
}

// High-level module DEPENDS ON low-level module (BAD!)
class OrderService {
	private paymentProcessor: StripePaymentProcessor; // ❌ Depends on concrete class
	
	constructor() {
		this.paymentProcessor = new StripePaymentProcessor(); // ❌ Direct instantiation
	}
	
	async checkout(order: Order, paymentToken: string): Promise<void> {
		const total = order.calculateTotal();
		
		// Locked into Stripe - can't switch payment processors!
		const success = this.paymentProcessor.processPayment(total, paymentToken);
		
		if (success) {
			order.status = 'paid';
			await this.saveOrder(order);
		}
	}
	
	private async saveOrder(order: Order): Promise<void> {
		// Save order to database
	}
}
```
In the above example OrderService directly depends on the StripePaymentProcessor. There is no way to introduce a different payment processor without significant changes to the OrderService. And it is very hard to test order service without calling actual stripe APIs. Because the high level module OrderService is depending on the low level module StripePaymentProcessor.
```
// Abstraction (interface) - high-level concept
interface PaymentProcessor {
	processPayment(amount: number, paymentDetails: PaymentDetails): Promise<PaymentResult>;
}

interface PaymentDetails {
	token?: string;
	email?: string;
	cardNumber?: string;
}

interface PaymentResult {
	success: boolean;
	transactionId?: string;
	errorMessage?: string;
}

// Low-level module depends on abstraction
class StripePaymentProcessor implements PaymentProcessor {
	async processPayment(amount: number, details: PaymentDetails): Promise<PaymentResult> {
		// payment process implementation
	}
}

// Another low-level module - also depends on abstraction
class PayPalPaymentProcessor implements PaymentProcessor {
	async processPayment(amount: number, details: PaymentDetails): Promise<PaymentResult> {
		// payment process implementation
	}
}

// Another implementation - cryptocurrency
class CryptoPaymentProcessor implements PaymentProcessor {
	async processPayment(amount: number, details: PaymentDetails): Promise<PaymentResult> {
		console.log(`Processing $${amount} via Cryptocurrency`);
		// Crypto payment logic
		return { success: true, transactionId: 'crypto-tx-123' };
	}
}

// High-level module depends on abstraction (NOT concrete class)
class OrderService {
	// ✅ Depends on interface, not concrete implementation
	constructor(private paymentProcessor: PaymentProcessor) {}
	
	async checkout(order: Order, paymentDetails: PaymentDetails): Promise<void> {
		const total = order.calculateTotal();
		
		// ✅ Works with ANY payment processor!
		const result = await this.paymentProcessor.processPayment(total, paymentDetails);
		
		if (result.success) {
			order.status = 'paid';
			order.transactionId = result.transactionId;
			await this.saveOrder(order);
		} else {
			throw new Error(`Payment failed: ${result.errorMessage}`);
		}
	}
	
	private async saveOrder(order: Order): Promise<void> {
		// Save order to database
	}
}

// Usage - Inject the dependency

// Use Stripe
const stripeProcessor = new StripePaymentProcessor();
const orderService1 = new OrderService(stripeProcessor);
await orderService1.checkout(order, { token: 'tok_stripe123' });

// Switch to PayPal - NO CHANGES to OrderService!
const paypalProcessor = new PayPalPaymentProcessor();
const orderService2 = new OrderService(paypalProcessor);
await orderService2.checkout(order, { email: 'user@example.com' });

// Add Crypto - NO CHANGES to OrderService!
const cryptoProcessor = new CryptoPaymentProcessor();
const orderService3 = new OrderService(cryptoProcessor);
await orderService3.checkout(order, { token: 'crypto_wallet_address' });

// Testing is easy - use a mock!
class MockPaymentProcessor implements PaymentProcessor {
	async processPayment(amount: number, details: PaymentDetails): Promise<PaymentResult> {
		return { success: true, transactionId: 'mock-tx-123' };
	}
}

// Test without calling real payment APIs
const mockProcessor = new MockPaymentProcessor();
const orderServiceTest = new OrderService(mockProcessor);
await orderServiceTest.checkout(testOrder, { token: 'test' });
```
Look at the above example. In here the high level module and the low level module both depends on the abstractions. Much easier add new payment processors, switch between different payment processors and to test as well. 
Above explains the first part of the definition, high level modules should not depend on low level modules. Instead both should depend on abstractions. Now to the second part of this. Abstractions should not depend on details, details should depend on abstractions. What this means is the abstractions should be generic, and should not contain information related to any concrete implementations. Consider the below example.
```
// This is the abstraction (interface)
interface PaymentProcessor {
	// ❌ Interface mentions Stripe-specific details
	processPayment(amount: number, stripeToken: string): Promise<StripeChargeResult>;	
	getStripeCustomerId(): string;
	setupStripeWebhook(): void;
}
```
In here the payment processor interface is contaminated with stripeToken parameter and StripeChargeResult return type. Other payment processors do not have a stripeToken but still need to accept the parameter. Note that in the above corrected example we used a PaymentDetails object here, making it a parameter that all payment processors can accept with their needed token type. These abstractions should not be implemented like this, depending on the details.
The second part of the definition states: details should depend on abstractions. This means the **abstraction should be designed first based on business needs**, and concrete implementations should then conform to that abstraction - not the other way around.
```
// Stripe implementation comes first
class StripePaymentProcessor {
	processStripePayment(amountInCents: number, token: string): StripeCharge {
		return stripe.charges.create({
			amount: amountInCents,
			source: token
		});
	}
	
	getStripeCustomer(customerId: string): StripeCustomer {
		return stripe.customers.retrieve(customerId);
	}
}

// Now interface is created to match Stripe
interface PaymentProcessor {
	// ❌ Interface shaped to fit Stripe's implementation
	processStripePayment(amountInCents: number, token: string): StripeCharge;
	getStripeCustomer(customerId: string): StripeCustomer;
}

// PayPal is forced to fit Stripe's shape
class PayPalProcessor implements PaymentProcessor {
	processStripePayment(amountInCents: number, token: string): StripeCharge { 
		// ❌ This makes no sense - PayPal returning StripeCharge? 
		// ❌ PayPal doesn't use tokens the same way 
		// ❌ PayPal uses dollars not cents 
		// The detail (Stripe) dictated the abstraction, forcing awkward implementations 
		throw new Error("This design is fundamentally broken"); }
}
```
In the above example the interface is built to suit the stripe payment processor, and in the end now other payment processors also have to follow the same structure accepting and returning data which doesn't make sense to the method.