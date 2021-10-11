The following is an incomplete basic example of a Engine View integrated into a Qt `QWindow` using standard Source Engine interfaces.

```
class CEngineView : public QWindow
{
public:

	CEngineView()
	{
		g_pMaterialSystem->AddView( handle()->winId() );
		g_pMaterialSystem->SetMode( handle()->winId(), GLOBAL_MATSYS_CFG );
	}
	~CEngineView()
	{
		g_pMaterialSystem->RemoveView( handle()->winId() );
	}

	void focusInEvent( QFocusEvent *ev ) override
	{
		g_pInputSystem->AttachToWindow( handle()->winId() );
	}
	void focusOutEvent( QFocusEvent *ev ) override
	{
		g_pInputSystem->DetachFromWindow();
	}
	void paintEvent( QPaintEvent *event ) override
	{
		RenderFrame();
	}

	void RenderFrame()
	{
		g_pMaterialSystem->SetView( handle()->winId() );

		CMatRenderContextPtr pRenderContext( g_pMaterialSystem );
		pRenderContext->Viewport( x(), y(), width(), height() );
		pRenderContext->ClearColor4ub( 0, 0, 0, 255 );
		pRenderContext->ClearBuffers( true, true, true );

		pRenderContext->MatrixMode( MATERIAL_VIEW );
		pRenderContext->PushMatrix();
		pRenderContext->LoadIdentity();

		pRenderContext->MatrixMode( MATERIAL_PROJECTION );
		pRenderContext->PushMatrix();
		pRenderContext->LoadIdentity();

		pRenderContext->PerspectiveX( fov, aspect, near, far );
		
		pRenderContext->BeginFrame( frameTime );

		pRenderContext->EndFrame();

		pRenderContext->MatrixMode( MATERIAL_VIEW );
		pRenderContext->PopMatrix();

		pRenderContext->MatrixMode( MATERIAL_PROJECTION );
		pRenderContext->PopMatrix();

		pRenderContext->SwapBuffers();
		pRenderContext.Release();
	}
};```