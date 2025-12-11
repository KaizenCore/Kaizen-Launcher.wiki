# Cloud Storage

Sync your world backups to cloud storage providers for safe keeping.

## Supported Providers

| Provider | Authentication | Best For |
|----------|----------------|----------|
| **Google Drive** | OAuth | Personal use |
| **Dropbox** | OAuth | Easy setup |
| **Nextcloud** | WebDAV | Self-hosted |
| **S3** | Access Keys | Enterprise |

## Configuration

### Google Drive

1. Go to **Settings** > **Cloud**
2. Select **Google Drive**
3. Click **Sign in with Google**
4. Enter the device code at google.com/device
5. Wait for authentication
6. Select folder (optional)

### Dropbox

1. Go to **Settings** > **Cloud**
2. Select **Dropbox**
3. Click **Sign in with Dropbox**
4. Enter the device code
5. Wait for authentication

### Nextcloud

1. Go to **Settings** > **Cloud**
2. Select **Nextcloud**
3. Enter:
   - Server URL (e.g., `https://cloud.example.com`)
   - Username
   - Password or App Password
4. Click **Test Connection**
5. Save settings

### S3-Compatible Storage

Works with AWS S3, MinIO, Backblaze B2, etc.

1. Go to **Settings** > **Cloud**
2. Select **S3**
3. Enter:
   - Endpoint URL
   - Bucket name
   - Access Key ID
   - Secret Access Key
   - Region (optional)
4. Click **Test Connection**
5. Save settings

## Using Cloud Backups

### Manual Upload

1. Open instance **Worlds** tab
2. Create a backup (or use existing)
3. Click cloud upload icon
4. Wait for upload to complete

### Auto-Upload

Enable automatic cloud sync:

1. Go to **Settings** > **Cloud**
2. Enable **Auto-Upload**
3. New backups are synced automatically

### Sync Status

Backups show sync status:

| Status | Meaning |
|--------|---------|
| **Synced** | Uploaded successfully |
| **Pending** | Waiting to upload |
| **Uploading** | Currently uploading |
| **Failed** | Upload error |

### Backups Page

View all cloud-synced backups:

1. Go to **Backups** page
2. See cloud status for each backup
3. Re-upload failed backups
4. Filter by sync status

## Storage Management

### Viewing Usage

Check cloud storage usage in Settings.

### Deleting Cloud Backups

1. Delete local backup
2. Cloud copy remains (manual deletion needed)

## Troubleshooting

### Authentication Failed
- Try signing out and back in
- Check internet connection
- Verify credentials are correct

### Upload Failed
- Check internet connection
- Verify storage quota
- Try smaller backup

### Nextcloud Issues
- Verify server URL is correct
- Use App Password instead of main password
- Check WebDAV is enabled

### S3 Issues
- Verify endpoint URL
- Check access keys are correct
- Verify bucket exists and is accessible

## Security

### Credential Storage
- OAuth tokens encrypted with AES-256-GCM
- Passwords encrypted before storage
- No plaintext credentials

### Data in Transit
- All uploads use HTTPS
- OAuth uses secure token exchange

---

*See also: [Servers](Servers) | [Discord Integration](Discord-Integration)*
