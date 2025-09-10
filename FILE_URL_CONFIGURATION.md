# File URL Configuration

This document explains how to configure and use the base URL system for images and files in your Laravel application.

## Overview

The application now includes a comprehensive file URL system that allows you to:
- Set custom base URLs for file access
- Use CDN URLs for better performance
- Force HTTPS for security
- Maintain consistency across different environments

## Configuration

### Environment Variables

Add these variables to your `.env` file:

```env
# Basic configuration
APP_URL=https://yourdomain.com
FILE_BASE_URL=https://yourdomain.com
FILE_DEFAULT_DISK=public
FILE_URL_PATH=storage
FILE_FORCE_HTTPS=true

# CDN configuration (optional)
FILE_CDN_ENABLED=false
FILE_CDN_URL=https://cdn.yourdomain.com
```

### Configuration Options

| Variable | Description | Default |
|----------|-------------|---------|
| `FILE_BASE_URL` | Custom base URL for files | Uses `APP_URL` |
| `FILE_DEFAULT_DISK` | Default storage disk | `public` |
| `FILE_URL_PATH` | Path for file access | `storage` |
| `FILE_FORCE_HTTPS` | Force HTTPS for file URLs | `false` |
| `FILE_CDN_ENABLED` | Enable CDN for files | `false` |
| `FILE_CDN_URL` | CDN base URL | `null` |

## Usage

### In PHP Code

```php
// Using the helper function
$imageUrl = file_url('images/logo.png');
$attachmentUrl = file_url($quotationAttachment->file_path);

// Using the storage helper
$storageUrl = storage_url('documents/file.pdf');

// With specific disk
$s3Url = file_url('images/photo.jpg', 's3');
```

### In Blade Templates

```blade
{{-- Using helper function --}}
<img src="{{ file_url($company->logo_path) }}" alt="Logo">

{{-- Using Blade directive --}}
<img src="@fileUrl($company->logo_path)" alt="Logo">

{{-- For attachments --}}
<a href="{{ $attachment->file_url }}">Download File</a>

{{-- In forms --}}
<img src="{{ file_url($product->image_path) }}" alt="Product Image">
```

### In Models

The models `QuotationAttachment` and `PaymentAttachment` now automatically use the new URL system:

```php
// This will use the configured base URL
$url = $quotationAttachment->file_url;
$url = $paymentAttachment->file_url;
```

## Examples

### Local Development
```env
APP_URL=http://localhost:8000
FILE_BASE_URL=http://localhost:8000
FILE_FORCE_HTTPS=false
```

### Production with CDN
```env
APP_URL=https://yourdomain.com
FILE_BASE_URL=https://yourdomain.com
FILE_CDN_ENABLED=true
FILE_CDN_URL=https://cdn.yourdomain.com
FILE_FORCE_HTTPS=true
```

### Proxy/Reverse Proxy Setup
```env
APP_URL=https://yourdomain.com
FILE_BASE_URL=https://yourdomain.com
FILE_URL_PATH=storage
FILE_FORCE_HTTPS=true
```

## Migration from Old System

### Before (Old way)
```blade
<img src="{{ Storage::url($company->logo_path) }}" alt="Logo">
<img src="{{ asset('storage/' . $attachment->file_path) }}" alt="File">
```

### After (New way)
```blade
<img src="{{ file_url($company->logo_path) }}" alt="Logo">
<img src="{{ $attachment->file_url }}" alt="File">
```

## Benefits

1. **Consistent URLs**: All file URLs use the same base URL configuration
2. **Environment Flexibility**: Easy to switch between development, staging, and production
3. **CDN Support**: Built-in CDN support for better performance
4. **Security**: Force HTTPS option for secure file delivery
5. **Maintainability**: Centralized configuration for all file URLs

## Troubleshooting

### Files not loading
1. Check that `APP_URL` is correctly set
2. Ensure the storage link is created: `php artisan storage:link`
3. Verify file permissions on storage directory

### CDN not working
1. Check `FILE_CDN_ENABLED=true`
2. Verify `FILE_CDN_URL` is correct
3. Ensure CDN is properly configured and serving files

### HTTPS issues
1. Set `FILE_FORCE_HTTPS=true` in production
2. Verify SSL certificate is valid
3. Check if your server supports HTTPS

## Advanced Configuration

### Custom Storage Disks
You can configure additional storage disks in `config/filesystems.php`:

```php
'disks' => [
    'public' => [
        'driver' => 'local',
        'root' => storage_path('app/public'),
        'url' => env('APP_URL').'/storage',
        'visibility' => 'public',
    ],
    'cdn' => [
        'driver' => 's3',
        'key' => env('AWS_ACCESS_KEY_ID'),
        'secret' => env('AWS_SECRET_ACCESS_KEY'),
        'region' => env('AWS_DEFAULT_REGION'),
        'bucket' => env('AWS_BUCKET'),
        'url' => env('AWS_URL'),
    ],
],
```

Then use them with:
```php
$url = file_url('images/photo.jpg', 'cdn');
``` 