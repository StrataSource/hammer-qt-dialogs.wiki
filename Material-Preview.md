The following code is used to create a presentable Material (`.vmt`) Preview as a Qt `QImage` using standard Source Engine interfaces.
```
QImage *GetMaterialPreview( const QString &material )
{
	// Look for the requested material to preview
	IMaterial *pMaterial = g_pMaterialSystem->FindMaterial( material.c_str(), TEXTURE_GROUP_OTHER );
	if ( !pMaterial )
		return;
	
	int width = 0;
	int height = 0;

	// Get dimensions of the image to query required memory
	if ( pMaterial->GetPreviewImageProperties( &width, &height, nullptr, nullptr ) != MATERIAL_PREVIEW_IMAGE_OK )
		return nullptr;

	// Query required memory
	int bytes = ImageLoader::GetMemRequired( width, height, IMAGE_FORMAT_RGB888, false );

	unsigned char *pData = new unsigned char[bytes];
	if ( pMaterial->GetPreviewImage( pData, width, height, IMAGE_FORMAT_RGB888 ) != MATERIAL_PREVIEW_IMAGE_OK )
		return nullptr;

	// Construct the QImage
	QImage *pPreview = new QImage( QImage::fromData( pData, bytes, QImage::Format::Format_RGB888 ) );

	// Delete the now unused data
	delete[] pData;

	return preview;
}
```