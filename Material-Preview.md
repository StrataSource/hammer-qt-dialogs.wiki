The following code is used to create a presentable Material (`.vmt`) Preview as a Qt `QImage` using standard Source Engine interfaces.
```
QImage GetMaterialPreview( const QString &material )
{
	// Look for the requested material to preview
	IMaterial *pMaterial = g_pMaterialSystem->FindMaterial( material.c_str(), TEXTURE_GROUP_OTHER );
	if ( !pMaterial )
		return;
	
	int width = 0;
	int height = 0;
	ImageFormat format = IMAGE_FORMAT_UNKNOWN;
	bool translucent = false;

	// Get some info to allocate memory for the preview image
	if ( pMaterial->GetPreviewImageProperties( &width, &height, &format, &translucent ) != MATERIAL_PREVIEW_IMAGE_OK )
		return QImage( { 0, 0 }, QImage::Format::Format_Unknown );

	int bytes = ImageLoader::GetMemRequired( width, height, format, false );
	unsigned char *data = new unsigned char[bytes];

	if ( pMaterial->GetPreviewImage( data, width, height, format ) != MATERIAL_PREVIEW_IMAGE_OK )
		return QImage( { 0, 0 }, QImage::Format::Format_Unknown );
	
	// If the pixel format isn't RGB888, convert to it so we can
	// can guarantee Qt will accept it
	if ( format != IMAGE_FORMAT_RGB888 )
	{
		// Determine how much memory is needed with the new pixel format
		bytes = ImageLoader::GetMemRequired( width, height, format, false );
		unsigned char *convertedData = new unsigned char[bytes];

		// Get the new image and delete the old data
		ImageLoader::ConvertImageFormat( data, format, convertedData, IMAGE_FORMAT_RGB888, width, height );
		delete[] data;

		// Update the old image
		data = convertedData;
		format = IMAGE_FORMAT_RGB888;
	}

	// Return the newly created image preview and cleanup the old data
	QImage preview = QImage::fromData( data, bytes, QImage::Format::Format_RGB888 );
	delete[] data;
	return preview;
}
```