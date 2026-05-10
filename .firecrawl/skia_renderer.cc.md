[chromium](https://chromium.googlesource.com/?format=HTML)/ [chromium](https://chromium.googlesource.com/chromium/)/ [src](https://chromium.googlesource.com/chromium/src/)/ [5cf10da1527d2cb4bc3bb7a1d3d143f44a1d8748](https://chromium.googlesource.com/chromium/src/+/5cf10da1527d2cb4bc3bb7a1d3d143f44a1d8748)/ [.](https://chromium.googlesource.com/chromium/src/+/5cf10da1527d2cb4bc3bb7a1d3d143f44a1d8748/)/ [components](https://chromium.googlesource.com/chromium/src/+/5cf10da1527d2cb4bc3bb7a1d3d143f44a1d8748/components)/ [viz](https://chromium.googlesource.com/chromium/src/+/5cf10da1527d2cb4bc3bb7a1d3d143f44a1d8748/components/viz)/ [service](https://chromium.googlesource.com/chromium/src/+/5cf10da1527d2cb4bc3bb7a1d3d143f44a1d8748/components/viz/service)/ [display](https://chromium.googlesource.com/chromium/src/+/5cf10da1527d2cb4bc3bb7a1d3d143f44a1d8748/components/viz/service/display)/skia\_renderer.cc

blob: 65134a6b5c34a4bb0c0e15e35589d499f5e82134 \[ [file](https://chromium.googlesource.com/chromium/src/+/5cf10da1527d2cb4bc3bb7a1d3d143f44a1d8748/components/viz/service/display/skia_renderer.cc)\]

|     |     |
| --- | --- |
|  | // Copyright 2012 The Chromium Authors. All rights reserved. |
|  | // Use of this source code is governed by a BSD-style license that can be |
|  | // found in the LICENSE file. |
|  |  |
|  | #include"components/viz/service/display/skia\_renderer.h" |
|  |  |
|  | #include<string> |
|  | #include<utility> |
|  |  |
|  | #include"base/bind.h" |
|  | #include"base/bits.h" |
|  | #include"base/command\_line.h" |
|  | #include"base/optional.h" |
|  | #include"base/synchronization/waitable\_event.h" |
|  | #include"base/trace\_event/trace\_event.h" |
|  | #include"build/build\_config.h" |
|  | #include"cc/base/math\_util.h" |
|  | #include"cc/paint/render\_surface\_filters.h" |
|  | #include"components/viz/common/display/renderer\_settings.h" |
|  | #include"components/viz/common/frame\_sinks/copy\_output\_request.h" |
|  | #include"components/viz/common/frame\_sinks/copy\_output\_util.h" |
|  | #include"components/viz/common/quads/debug\_border\_draw\_quad.h" |
|  | #include"components/viz/common/quads/picture\_draw\_quad.h" |
|  | #include"components/viz/common/quads/render\_pass\_draw\_quad.h" |
|  | #include"components/viz/common/quads/solid\_color\_draw\_quad.h" |
|  | #include"components/viz/common/quads/stream\_video\_draw\_quad.h" |
|  | #include"components/viz/common/quads/texture\_draw\_quad.h" |
|  | #include"components/viz/common/quads/tile\_draw\_quad.h" |
|  | #include"components/viz/common/quads/yuv\_video\_draw\_quad.h" |
|  | #include"components/viz/common/resources/platform\_color.h" |
|  | #include"components/viz/common/resources/resource\_format\_utils.h" |
|  | #include"components/viz/common/skia\_helper.h" |
|  | #include"components/viz/service/display/display\_resource\_provider.h" |
|  | #include"components/viz/service/display/output\_surface.h" |
|  | #include"components/viz/service/display/output\_surface\_frame.h" |
|  | #include"components/viz/service/display/renderer\_utils.h" |
|  | #include"components/viz/service/display/resource\_fence.h" |
|  | #include"components/viz/service/display/skia\_output\_surface.h" |
|  | #include"gpu/command\_buffer/client/gles2\_interface.h" |
|  | #include"gpu/command\_buffer/common/sync\_token.h" |
|  | #include"skia/ext/opacity\_filter\_canvas.h" |
|  | #include"third\_party/skia/include/core/SkCanvas.h" |
|  | #include"third\_party/skia/include/core/SkColor.h" |
|  | #include"third\_party/skia/include/core/SkColorFilter.h" |
|  | #include"third\_party/skia/include/core/SkData.h" |
|  | #include"third\_party/skia/include/core/SkMatrix.h" |
|  | #include"third\_party/skia/include/core/SkOverdrawCanvas.h" |
|  | #include"third\_party/skia/include/core/SkPath.h" |
|  | #include"third\_party/skia/include/core/SkPixelRef.h" |
|  | #include"third\_party/skia/include/core/SkShader.h" |
|  | #include"third\_party/skia/include/core/SkString.h" |
|  | #include"third\_party/skia/include/effects/SkColorFilterImageFilter.h" |
|  | #include"third\_party/skia/include/effects/SkGradientShader.h" |
|  | #include"third\_party/skia/include/effects/SkImageFilters.h" |
|  | #include"third\_party/skia/include/effects/SkOverdrawColorFilter.h" |
|  | #include"third\_party/skia/include/effects/SkShaderMaskFilter.h" |
|  | #include"third\_party/skia/include/gpu/GrBackendSurface.h" |
|  | #include"third\_party/skia/include/third\_party/skcms/skcms.h" |
|  | #include"third\_party/skia/src/core/SkColorFilterPriv.h" |
|  | #include"ui/gfx/color\_transform.h" |
|  | #include"ui/gfx/geometry/axis\_transform2d.h" |
|  | #include"ui/gfx/geometry/rect\_conversions.h" |
|  | #include"ui/gfx/skia\_util.h" |
|  | #include"ui/gfx/transform.h" |
|  |  |
|  | namespace viz { |
|  |  |
|  | namespace{ |
|  |  |
|  | // Smallest unit that impacts anti-aliasing output. We use this to determine |
|  | // when an exterior edge (with AA) has been clipped (no AA). The specific value |
|  | // was chosen to match that used by gl\_renderer. |
|  | staticconstfloat kAAEpsilon =1.0f/1024.0f; |
|  |  |
|  | // The gfx::QuadF draw\_region passed to DoDrawQuad, converted to Skia types |
|  | structSkDrawRegion{ |
|  | SkDrawRegion()=default; |
|  | explicitSkDrawRegion(const gfx::QuadF& draw\_region); |
|  |  |
|  | SkPoint points\[4\]; |
|  | }; |
|  |  |
|  | // Additional YUV information to skia renderer to draw 9- and 10- bits color. |
|  | structYUVInput{ |
|  | YUVInput(){ memset(this,0,sizeof(\*this));} |
|  | float offset; |
|  | float multiplier; |
|  | }; |
|  |  |
|  | SkDrawRegion::SkDrawRegion(const gfx::QuadF& draw\_region){ |
|  | points\[0\]= gfx::PointFToSkPoint(draw\_region.p1()); |
|  | points\[1\]= gfx::PointFToSkPoint(draw\_region.p2()); |
|  | points\[2\]= gfx::PointFToSkPoint(draw\_region.p3()); |
|  | points\[3\]= gfx::PointFToSkPoint(draw\_region.p4()); |
|  | } |
|  |  |
|  | boolIsTextureResource(DisplayResourceProvider\* resource\_provider, |
|  | ResourceId resource\_id){ |
|  | return!resource\_provider->IsResourceSoftwareBacked(resource\_id); |
|  | } |
|  |  |
|  | voidApplyExplicitScissor(constDrawQuad\* quad, |
|  | const gfx::Rect& scissor\_rect, |
|  | const gfx::Transform& device\_transform, |
|  | unsigned\* aa\_flags, |
|  | gfx::RectF\* vis\_rect){ |
|  | // Inset rectangular edges and turn off the AA for clipped edges. Operates in |
|  | // the quad's space, so apply inverse of transform to get new scissor |
|  | gfx::RectF scissor(scissor\_rect); |
|  | device\_transform.TransformRectReverse(&scissor); |
|  |  |
|  | float left\_inset = scissor.x()- vis\_rect->x(); |
|  | float top\_inset = scissor.y()- vis\_rect->y(); |
|  | float right\_inset = vis\_rect->right()- scissor.right(); |
|  | float bottom\_inset = vis\_rect->bottom()- scissor.bottom(); |
|  |  |
|  | if(left\_inset >= kAAEpsilon){ |
|  | \*aa\_flags &=~SkCanvas::kLeft\_QuadAAFlag; |
|  | }else{ |
|  | left\_inset =0; |
|  | } |
|  | if(top\_inset >= kAAEpsilon){ |
|  | \*aa\_flags &=~SkCanvas::kTop\_QuadAAFlag; |
|  | }else{ |
|  | top\_inset =0; |
|  | } |
|  | if(right\_inset >= kAAEpsilon){ |
|  | \*aa\_flags &=~SkCanvas::kRight\_QuadAAFlag; |
|  | }else{ |
|  | right\_inset =0; |
|  | } |
|  | if(bottom\_inset >= kAAEpsilon){ |
|  | \*aa\_flags &=~SkCanvas::kBottom\_QuadAAFlag; |
|  | }else{ |
|  | bottom\_inset =0; |
|  | } |
|  |  |
|  | vis\_rect->Inset(left\_inset, top\_inset, right\_inset, bottom\_inset); |
|  | } |
|  |  |
|  | unsignedGetCornerAAFlags(constDrawQuad\* quad, |
|  | constSkPoint& vertex, |
|  | unsigned edge\_mask){ |
|  | // Returns mask of SkCanvas::QuadAAFlags, with bits set for each edge of the |
|  | // shared quad state's quad\_layer\_rect that vertex is touching. |
|  |  |
|  | unsigned mask =SkCanvas::kNone\_QuadAAFlags; |
|  | if(std::abs(vertex.x())< kAAEpsilon) |
|  | mask \|=SkCanvas::kLeft\_QuadAAFlag; |
|  | if(std::abs(vertex.x()- quad->shared\_quad\_state->quad\_layer\_rect.width())< |
|  | kAAEpsilon) |
|  | mask \|=SkCanvas::kRight\_QuadAAFlag; |
|  | if(std::abs(vertex.y())< kAAEpsilon) |
|  | mask \|=SkCanvas::kTop\_QuadAAFlag; |
|  | if(std::abs(vertex.y()- quad->shared\_quad\_state->quad\_layer\_rect.height())< |
|  | kAAEpsilon) |
|  | mask \|=SkCanvas::kBottom\_QuadAAFlag; |
|  | // & with the overall edge\_mask to take into account edges that were clipped |
|  | // by the visible rect. |
|  | return mask & edge\_mask; |
|  | } |
|  |  |
|  | boolIsExteriorEdge(unsigned corner\_mask1,unsigned corner\_mask2){ |
|  | return(corner\_mask1 & corner\_mask2)!=0; |
|  | } |
|  |  |
|  | unsignedGetRectilinearEdgeFlags(constDrawQuad\* quad){ |
|  | // In the normal case, turn on AA for edges that represent the outside of |
|  | // the layer, and that aren't clipped by the visible rect. |
|  | unsigned mask =SkCanvas::kNone\_QuadAAFlags; |
|  | if(quad->IsLeftEdge()&& |
|  | std::abs(quad->rect.x()- quad->visible\_rect.x())< kAAEpsilon) |
|  | mask \|=SkCanvas::kLeft\_QuadAAFlag; |
|  | if(quad->IsTopEdge()&& |
|  | std::abs(quad->rect.y()- quad->visible\_rect.y())< kAAEpsilon) |
|  | mask \|=SkCanvas::kTop\_QuadAAFlag; |
|  | if(quad->IsRightEdge()&& |
|  | std::abs(quad->rect.right()- quad->visible\_rect.right())< kAAEpsilon) |
|  | mask \|=SkCanvas::kRight\_QuadAAFlag; |
|  | if(quad->IsBottomEdge()&& |
|  | std::abs(quad->rect.bottom()- quad->visible\_rect.bottom())< kAAEpsilon) |
|  | mask \|=SkCanvas::kBottom\_QuadAAFlag; |
|  |  |
|  | return mask; |
|  | } |
|  |  |
|  | // This also modifies draw\_region to clean up any degeneracies |
|  | voidGetClippedEdgeFlags(constDrawQuad\* quad, |
|  | unsigned\* edge\_mask, |
|  | SkDrawRegion\* draw\_region){ |
|  | // Instead of trying to rotate vertices of draw\_region to align with Skia's |
|  | // edge label conventions, turn on an edge's label if it is aligned to any |
|  | // exterior edge. |
|  | unsigned p0Mask =GetCornerAAFlags(quad, draw\_region->points\[0\],\*edge\_mask); |
|  | unsigned p1Mask =GetCornerAAFlags(quad, draw\_region->points\[1\],\*edge\_mask); |
|  | unsigned p2Mask =GetCornerAAFlags(quad, draw\_region->points\[2\],\*edge\_mask); |
|  | unsigned p3Mask =GetCornerAAFlags(quad, draw\_region->points\[3\],\*edge\_mask); |
|  |  |
|  | unsigned mask =SkCanvas::kNone\_QuadAAFlags; |
|  | // The "top" is p0 to p1 |
|  | if(IsExteriorEdge(p0Mask, p1Mask)) |
|  | mask \|=SkCanvas::kTop\_QuadAAFlag; |
|  | // The "right" is p1 to p2 |
|  | if(IsExteriorEdge(p1Mask, p2Mask)) |
|  | mask \|=SkCanvas::kRight\_QuadAAFlag; |
|  | // The "bottom" is p2 to p3 |
|  | if(IsExteriorEdge(p2Mask, p3Mask)) |
|  | mask \|=SkCanvas::kBottom\_QuadAAFlag; |
|  | // The "left" is p3 to p0 |
|  | if(IsExteriorEdge(p3Mask, p0Mask)) |
|  | mask \|=SkCanvas::kLeft\_QuadAAFlag; |
|  |  |
|  | // If the clipped draw\_region has adjacent non-AA edges that touch the |
|  | // exterior edge (which should be AA'ed), move the degenerate vertex to the |
|  | // appropriate index so that Skia knows to construct a coverage ramp at that |
|  | // corner. This is not an ideal solution, but is the best hint we can give, |
|  | // given our limited information post-BSP splitting. |
|  | if(draw\_region->points\[2\]== draw\_region->points\[3\]){ |
|  | // The BSP splitting always creates degenerate quads with the duplicate |
|  | // vertex in the last two indices. |
|  | if(p0Mask &&!(mask &SkCanvas::kLeft\_QuadAAFlag)&& |
|  | !(mask &SkCanvas::kTop\_QuadAAFlag)){ |
|  | // Rewrite draw\_region from p0,p1,p2,p2 to p0,p1,p2,p0; top edge stays off |
|  | // right edge is preserved, bottom edge turns off, left edge turns on |
|  | draw\_region->points\[3\]= draw\_region->points\[0\]; |
|  | mask =SkCanvas::kLeft\_QuadAAFlag \|(mask &SkCanvas::kRight\_QuadAAFlag); |
|  | }elseif(p1Mask &&!(mask &SkCanvas::kTop\_QuadAAFlag)&& |
|  | !(mask &SkCanvas::kRight\_QuadAAFlag)){ |
|  | // Rewrite draw\_region to p0,p1,p1,p2; top edge stays off, right edge |
|  | // turns on, bottom edge turns off, left edge is preserved |
|  | draw\_region->points\[2\]= draw\_region->points\[1\]; |
|  | mask =SkCanvas::kRight\_QuadAAFlag \|(mask &SkCanvas::kLeft\_QuadAAFlag); |
|  | } |
|  | // p2 could follow the same process, but if its adjacent edges are AA |
|  | // (skipping the degenerate edge to p3), it's actually already in the |
|  | // desired vertex ordering; and since p3 is in the same location, it's |
|  | // equivalent to p2 so it doesn't need checking either. |
|  | }// Else not degenerate, so can't to correct non-AA corners touching AA edge |
|  |  |
|  | \*edge\_mask = mask; |
|  | } |
|  |  |
|  | boolIsAAForcedOff(constDrawQuad\* quad){ |
|  | switch(quad->material){ |
|  | caseDrawQuad::Material::kPictureContent: |
|  | returnPictureDrawQuad::MaterialCast(quad)->force\_anti\_aliasing\_off; |
|  | caseDrawQuad::Material::kRenderPass: |
|  | returnRenderPassDrawQuad::MaterialCast(quad)->force\_anti\_aliasing\_off; |
|  | caseDrawQuad::Material::kSolidColor: |
|  | returnSolidColorDrawQuad::MaterialCast(quad)->force\_anti\_aliasing\_off; |
|  | caseDrawQuad::Material::kTiledContent: |
|  | returnTileDrawQuad::MaterialCast(quad)->force\_anti\_aliasing\_off; |
|  | caseDrawQuad::Material::kYuvVideoContent: |
|  | caseDrawQuad::Material::kStreamVideoContent: |
|  | caseDrawQuad::Material::kTextureContent: |
|  | // This is done to match the behaviour of GLRenderer and we can revisit it |
|  | // later. |
|  | returntrue; |
|  | default: |
|  | returnfalse; |
|  | } |
|  | } |
|  |  |
|  | SkFilterQualityGetFilterQuality(constDrawQuad\* quad){ |
|  | bool nearest\_neighbor; |
|  | switch(quad->material){ |
|  | caseDrawQuad::Material::kPictureContent: |
|  | nearest\_neighbor =PictureDrawQuad::MaterialCast(quad)->nearest\_neighbor; |
|  | break; |
|  | caseDrawQuad::Material::kTextureContent: |
|  | nearest\_neighbor =TextureDrawQuad::MaterialCast(quad)->nearest\_neighbor; |
|  | break; |
|  | caseDrawQuad::Material::kTiledContent: |
|  | nearest\_neighbor =TileDrawQuad::MaterialCast(quad)->nearest\_neighbor; |
|  | break; |
|  | default: |
|  | // Other quad types do not expose filter quality, so default to bilinear |
|  | // TODO(penghuang): figure out how to set correct filter quality for YUV |
|  | // and video stream quads. |
|  | nearest\_neighbor =false; |
|  | break; |
|  | } |
|  |  |
|  | return nearest\_neighbor ? kNone\_SkFilterQuality : kLow\_SkFilterQuality; |
|  | } |
|  |  |
|  | // Returns kFast if sampling outside of vis\_tex\_coords due to AA or bilerp will |
|  | // not go outside of the content area, or if the content area is the full image |
|  | // (in which case hardware clamping handles it automatically). Different quad |
|  | // types have different rules for the content area within the image. |
|  | SkCanvas::SrcRectConstraintGetTextureConstraint( |
|  | constSkImage\* image, |
|  | const gfx::RectF& vis\_tex\_coords, |
|  | const gfx::RectF& valid\_texel\_bounds){ |
|  | bool fills\_left = valid\_texel\_bounds.x()<=0.f; |
|  | bool fills\_right = valid\_texel\_bounds.right()>= image->width(); |
|  | bool fills\_top = valid\_texel\_bounds.y()<=0.f; |
|  | bool fills\_bottom = valid\_texel\_bounds.bottom()>= image->height(); |
|  | if(fills\_left && fills\_right && fills\_top && fills\_bottom){ |
|  | // The entire image is contained in the content area, so hardware clamping |
|  | // ensures only content texels are sampled |
|  | returnSkCanvas::kFast\_SrcRectConstraint; |
|  | } |
|  |  |
|  | gfx::RectF safe\_texels = valid\_texel\_bounds; |
|  | safe\_texels.Inset(0.5f,0.5f); |
|  |  |
|  | // Check each axis independently; tile quads may only need clamping on one |
|  | // side (e.g. right or bottom) and this logic doesn't fully match a simple |
|  | // contains() check. |
|  | if((!fills\_left && vis\_tex\_coords.x()< safe\_texels.x())\|\| |
|  | (!fills\_right && vis\_tex\_coords.right()> safe\_texels.right())){ |
|  | returnSkCanvas::kStrict\_SrcRectConstraint; |
|  | } |
|  | if((!fills\_top && vis\_tex\_coords.y()< safe\_texels.y())\|\| |
|  | (!fills\_bottom && vis\_tex\_coords.bottom()> safe\_texels.bottom())){ |
|  | returnSkCanvas::kStrict\_SrcRectConstraint; |
|  | } |
|  |  |
|  | // The texture coordinates are far enough from the content area that even with |
|  | // bilerp and AA, it won't sample outside the content area |
|  | returnSkCanvas::kFast\_SrcRectConstraint; |
|  | } |
|  |  |
|  | // Return a color filter that multiplies the incoming color by the fixed alpha |
|  | sk\_sp<SkColorFilter>MakeOpacityFilter(float alpha, sk\_sp<SkColorFilter> in){ |
|  | SkColor alpha\_as\_color =SkColorSetA(SK\_ColorWHITE,255\* alpha); |
|  | // MakeModeFilter treats fixed color as src, and input color as dst. |
|  | // kDstIn is (srcAlpha \* dstColor, srcAlpha \* dstAlpha) so this makes the |
|  | // output color equal to input color \* alpha. |
|  | sk\_sp<SkColorFilter> opacity = |
|  | SkColorFilters::Blend(alpha\_as\_color,SkBlendMode::kDstIn); |
|  | if(in){ |
|  | return opacity->makeComposed(std::move(in)); |
|  | }else{ |
|  | return opacity; |
|  | } |
|  | } |
|  |  |
|  | // Porter-Duff blend mode utility functions, where the final color is |
|  | // represented as a weighted sum of the incoming src and existing dst color. |
|  | // See \[https://skia.org/user/api/SkBlendMode\_Reference\] |
|  |  |
|  | boolIsPorterDuffBlendMode(SkBlendMode blendMode){ |
|  | return blendMode <=SkBlendMode::kLastCoeffMode; |
|  | } |
|  |  |
|  | // Returns true if drawing transparent black with \|blendMode\| would modify the |
|  | // destination buffer. If false is returned, the draw would have no discernible |
|  | // effect on the pixel color so the entire draw can be skipped. |
|  | boolTransparentBlackAffectsOutput(SkBlendMode blendMode){ |
|  | SkBlendModeCoeff src, dst; |
|  | if(!SkBlendMode\_AsCoeff(blendMode,&src,&dst)){ |
|  | // An advanced blend mode that can't be represented as coefficients, so |
|  | // assume it modifies the output. |
|  | returntrue; |
|  | } |
|  | // True when the dst coefficient is not equal to 1 (when src = (0,0,0,0)) |
|  | return dst !=SkBlendModeCoeff::kOne && dst !=SkBlendModeCoeff::kISA && |
|  | dst !=SkBlendModeCoeff::kISC; |
|  | } |
|  |  |
|  | // Returns true if src content drawn with \|blendMode\| into a RenderPass would |
|  | // produce the exact same image as the original src content. |
|  | boolRenderPassPreservesContent(SkBlendMode blendMode){ |
|  | SkBlendModeCoeff src, dst; |
|  | if(!SkBlendMode\_AsCoeff(blendMode,&src,&dst)){ |
|  | returnfalse; |
|  | } |
|  | // True when src coefficient is equal to 1 (when dst = (0,0,0,0)) |
|  | return src ==SkBlendModeCoeff::kOne \|\| src ==SkBlendModeCoeff::kIDA \|\| |
|  | src ==SkBlendModeCoeff::kIDC; |
|  | } |
|  |  |
|  | // Returns true if src content draw with \|blendMode\| into an empty RenderPass |
|  | // would produce a transparent black image. |
|  | boolRenderPassRemainsTransparent(SkBlendMode blendMode){ |
|  | SkBlendModeCoeff src, dst; |
|  | if(!SkBlendMode\_AsCoeff(blendMode,&src,&dst)){ |
|  | returnfalse; |
|  | } |
|  |  |
|  | // True when src coefficient is equal to 0 (when dst = (0,0,0,0)) |
|  | return src ==SkBlendModeCoeff::kZero \|\| src ==SkBlendModeCoeff::kDA \|\| |
|  | src ==SkBlendModeCoeff::kDC; |
|  | } |
|  |  |
|  | }// namespace |
|  |  |
|  | // chrome style prevents this from going in skia\_renderer.h, but since it |
|  | // uses base::Optional, the style also requires it to have a declared ctor |
|  | SkiaRenderer::BatchedQuadState::BatchedQuadState()=default; |
|  |  |
|  | // Parameters needed to draw a RenderPassDrawQuad. |
|  | structSkiaRenderer::DrawRPDQParams{ |
|  | explicitDrawRPDQParams(const gfx::RectF& visible\_rect); |
|  |  |
|  | // Root of the calculated image filter DAG to be applied to the render pass. |
|  | sk\_sp<SkImageFilter> image\_filter =nullptr; |
|  | // If \|image\_filter\| can be represented as a single color filter, this will |
|  | // be that filter. \|image\_filter\| will still be non-null. |
|  | sk\_sp<SkColorFilter> color\_filter =nullptr; |
|  | // Root of the calculated backdrop filter DAG to be applied to the render pass |
|  | sk\_sp<SkImageFilter> backdrop\_filter =nullptr; |
|  | // Resolved mask image and calculated transform matrix |
|  | sk\_sp<SkImage> mask\_image =nullptr; |
|  | SkMatrix mask\_to\_quad\_matrix; |
|  | // Backdrop border box for the render pass, to clip backdrop-filtered content |
|  | base::Optional<gfx::RRectF> backdrop\_filter\_bounds; |
|  | // The content space bounds that includes any filtered extents. If empty, |
|  | // the draw can be skipped. |
|  | gfx::Rect filter\_bounds; |
|  | // The additional matrix to concatenate to the SkCanvas after image filters |
|  | // have been configured so that the DrawQuadParams geometry is properly mapped |
|  | // (i.e. when set, \|visible\_rect\| and \|draw\_region\| must be pre-transformed by |
|  | // this before \|content\_device\_transform\|). |
|  | base::Optional<SkMatrix> bypass\_transform; |
|  | // The pre-filter clip to apply to the bypassed content of the RenderPass. |
|  | // This limits the bypassed content to the output rect of the RenderPass; it |
|  | // is in the same space as \|backdrop\_filter\_bounds\| and \|filter\_bounds\|. |
|  | base::Optional<gfx::RectF> bypass\_clip; |
|  |  |
|  | // True when there is an \|image\_filter\| and it's not equivalent to |
|  | // \|color\_filter\|. |
|  | bool has\_complex\_image\_filter()const{ |
|  | return image\_filter &&!color\_filter; |
|  | } |
|  |  |
|  | // True if the RenderPass's output rect would clip the visible contents that |
|  | // are bypassing the renderpass' offscreen buffer. |
|  | bool needs\_bypass\_clip(const gfx::RectF& content\_rect)const{ |
|  | if(bypass\_clip.has\_value()){ |
|  | DCHECK(bypass\_transform.has\_value()); |
|  | SkRect content\_bounds = |
|  | bypass\_transform->mapRect(gfx::RectFToSkRect(content\_rect)); |
|  | return!bypass\_clip->Contains(gfx::SkRectToRectF(content\_bounds)); |
|  | }else{ |
|  | returnfalse; |
|  | } |
|  | } |
|  | }; |
|  |  |
|  | SkiaRenderer::DrawRPDQParams::DrawRPDQParams(const gfx::RectF& visible\_rect) |
|  | : filter\_bounds(gfx::ToEnclosingRect(visible\_rect)){} |
|  |  |
|  | // State calculated from a DrawQuad and current renderer state, that is common |
|  | // to all DrawQuad rendering. |
|  | structSkiaRenderer::DrawQuadParams{ |
|  | DrawQuadParams()=default; |
|  | DrawQuadParams(const gfx::Transform& cdt, |
|  | const gfx::RectF& visible\_rect, |
|  | unsigned aa\_flags, |
|  | SkBlendMode blend\_mode, |
|  | float opacity, |
|  | SkFilterQuality filter\_quality, |
|  | const gfx::QuadF\* draw\_region); |
|  |  |
|  | // window\_matrix \* projection\_matrix \* quad\_to\_target\_transform normally, |
|  | // or quad\_to\_target\_transform if the remaining device transform is held in |
|  | // the DrawRPDQParams for a bypass quad. |
|  | gfx::Transform content\_device\_transform; |
|  | // The DrawQuad's visible\_rect, possibly explicitly clipped by the scissor |
|  | gfx::RectF visible\_rect; |
|  | // Initialized to the visible\_rect, relevant quad types should updated based |
|  | // on their specialized properties. |
|  | gfx::RectF vis\_tex\_coords; |
|  | // SkCanvas::QuadAAFlags, already taking into account settings |
|  | // (but not certain quad type's force\_antialias\_off bit) |
|  | unsigned aa\_flags; |
|  | // Final blend mode to use, respecting quad settings + opacity optimizations |
|  | SkBlendMode blend\_mode; |
|  | // Final opacity of quad |
|  | float opacity; |
|  | // Resolved filter quality from quad settings |
|  | SkFilterQuality filter\_quality; |
|  | // Optional restricted draw geometry, will point to a length 4 SkPoint array |
|  | // with its points in CW order matching Skia's vertex/edge expectations. |
|  | base::Optional<SkDrawRegion> draw\_region; |
|  | // Optional rounded corner clip to apply. If present, it will have been |
|  | // transformed to device space and ShouldApplyRoundedCorner returns true. |
|  | base::Optional<gfx::RRectF> rounded\_corner\_bounds; |
|  | // Optional device space clip to apply. If present, it is equal to the current |
|  | // \|scissor\_rect\_\| of the renderer. |
|  | base::Optional<gfx::Rect> scissor\_rect; |
|  |  |
|  | SkPaint paint()const{ |
|  | SkPaint p; |
|  | p.setFilterQuality(filter\_quality); |
|  | p.setBlendMode(blend\_mode); |
|  | p.setAlphaf(opacity); |
|  | p.setAntiAlias(aa\_flags !=SkCanvas::kNone\_QuadAAFlags); |
|  | return p; |
|  | } |
|  | }; |
|  |  |
|  | SkiaRenderer::DrawQuadParams::DrawQuadParams(const gfx::Transform& cdt, |
|  | const gfx::RectF& visible\_rect, |
|  | unsigned aa\_flags, |
|  | SkBlendMode blend\_mode, |
|  | float opacity, |
|  | SkFilterQuality filter\_quality, |
|  | const gfx::QuadF\* draw\_region) |
|  | : content\_device\_transform(cdt), |
|  | visible\_rect(visible\_rect), |
|  | vis\_tex\_coords(visible\_rect), |
|  | aa\_flags(aa\_flags), |
|  | blend\_mode(blend\_mode), |
|  | opacity(opacity), |
|  | filter\_quality(filter\_quality){ |
|  | if(draw\_region){ |
|  | this->draw\_region.emplace(\*draw\_region); |
|  | } |
|  | } |
|  |  |
|  | enumclassSkiaRenderer::BypassMode{ |
|  | // The RenderPass's contents' blendmode would have made a transparent black |
|  | // image |
|  | // and the RenderPass's own blend mode has no effect on transparent black. |
|  | kSkip, |
|  | // The renderPass's contents' creates a transparent image, but the |
|  | // RenderPass's |
|  | // own blend mode must still process the transparent pixels (e.g. certain |
|  | // filters |
|  | // affect transparent black). |
|  | kDrawTransparentQuad, |
|  | // Can draw the bypass quad with the modified parameters |
|  | kDrawBypassQuad |
|  | }; |
|  |  |
|  | // Scoped helper class for building SkImage from resource id. |
|  | classSkiaRenderer::ScopedSkImageBuilder{ |
|  | public: |
|  | ScopedSkImageBuilder(SkiaRenderer\* skia\_renderer, |
|  | ResourceId resource\_id, |
|  | SkAlphaType alpha\_type = kPremul\_SkAlphaType, |
|  | GrSurfaceOrigin origin = kTopLeft\_GrSurfaceOrigin); |
|  | ~ScopedSkImageBuilder()=default; |
|  |  |
|  | constSkImage\* sk\_image()const{return sk\_image\_;} |
|  |  |
|  | private: |
|  | base::Optional<DisplayResourceProvider::ScopedReadLockSkImage> lock\_; |
|  | constSkImage\* sk\_image\_ =nullptr; |
|  |  |
|  | DISALLOW\_COPY\_AND\_ASSIGN(ScopedSkImageBuilder); |
|  | }; |
|  |  |
|  | SkiaRenderer::ScopedSkImageBuilder::ScopedSkImageBuilder( |
|  | SkiaRenderer\* skia\_renderer, |
|  | ResourceId resource\_id, |
|  | SkAlphaType alpha\_type, |
|  | GrSurfaceOrigin origin){ |
|  | if(!resource\_id) |
|  | return; |
|  | auto\* resource\_provider = skia\_renderer->resource\_provider\_; |
|  | DCHECK(IsTextureResource(resource\_provider, resource\_id)); |
|  | if(!skia\_renderer->is\_using\_ddl()){ |
|  | // TODO(penghuang): remove this code when DDL is used everywhere. |
|  | lock\_.emplace(resource\_provider, resource\_id, alpha\_type, origin); |
|  | sk\_image\_ = lock\_->sk\_image(); |
|  | }else{ |
|  | float sdr\_scale\_factor = skia\_renderer->current\_frame()->sdr\_white\_level / |
|  | gfx::ColorSpace::kDefaultSDRWhiteLevel; |
|  | auto\* image\_context = |
|  | skia\_renderer->lock\_set\_for\_external\_use\_->LockResource( |
|  | resource\_id,/\*video\_plane=\*/false, sdr\_scale\_factor); |
|  | // \|ImageContext::image\| provides thread safety: (a) this ImageContext is |
|  | // only accessed by GPU thread after \|image\| is set and (b) the fields of |
|  | // ImageContext that are accessed by both compositor and GPU thread are no |
|  | // longer modified after \|image\| is set. |
|  | if(!image\_context->has\_image()){ |
|  | image\_context->set\_alpha\_type(alpha\_type); |
|  | image\_context->set\_origin(origin); |
|  | } |
|  | skia\_renderer->skia\_output\_surface\_->MakePromiseSkImage(image\_context); |
|  | LOG\_IF(ERROR,!image\_context->has\_image()) |
|  | <<"Failed to create the promise sk image."; |
|  | sk\_image\_ = image\_context->image().get(); |
|  | } |
|  | } |
|  |  |
|  | classSkiaRenderer::ScopedYUVSkImageBuilder{ |
|  | public: |
|  | ScopedYUVSkImageBuilder(SkiaRenderer\* skia\_renderer, |
|  | constYUVVideoDrawQuad\* quad, |
|  | sk\_sp<SkColorSpace> dst\_color\_space, |
|  | bool has\_color\_conversion\_filter){ |
|  | DCHECK(skia\_renderer->is\_using\_ddl()); |
|  | DCHECK(IsTextureResource(skia\_renderer->resource\_provider\_, |
|  | quad->y\_plane\_resource\_id())); |
|  | DCHECK(IsTextureResource(skia\_renderer->resource\_provider\_, |
|  | quad->u\_plane\_resource\_id())); |
|  | DCHECK(IsTextureResource(skia\_renderer->resource\_provider\_, |
|  | quad->v\_plane\_resource\_id())); |
|  | DCHECK(quad->a\_plane\_resource\_id()== kInvalidResourceId \|\| |
|  | IsTextureResource(skia\_renderer->resource\_provider\_, |
|  | quad->a\_plane\_resource\_id())); |
|  |  |
|  | SkYUVColorSpace yuv\_color\_space; |
|  | if(has\_color\_conversion\_filter){ |
|  | yuv\_color\_space = kIdentity\_SkYUVColorSpace; |
|  | }else{ |
|  | yuv\_color\_space = kRec601\_SkYUVColorSpace; |
|  | quad->video\_color\_space.ToSkYUVColorSpace(&yuv\_color\_space); |
|  | } |
|  |  |
|  | constbool is\_i420 = |
|  | quad->u\_plane\_resource\_id()!= quad->v\_plane\_resource\_id(); |
|  | constbool has\_alpha = quad->a\_plane\_resource\_id()!= kInvalidResourceId; |
|  | constsize\_t number\_of\_textures =(is\_i420 ?3:2)+(has\_alpha ?1:0); |
|  | std::vector<ExternalUseClient::ImageContext\*> contexts; |
|  | contexts.reserve(number\_of\_textures); |
|  | // Skia API ignores the color space information on the individual planes. |
|  | // Dropping them here avoids some LOG spam. |
|  | auto\* y\_context = skia\_renderer->lock\_set\_for\_external\_use\_->LockResource( |
|  | quad->y\_plane\_resource\_id(),true/\\* is\_video\_plane \*/); |
|  | contexts.push\_back(std::move(y\_context)); |
|  | auto\* u\_context = skia\_renderer->lock\_set\_for\_external\_use\_->LockResource( |
|  | quad->u\_plane\_resource\_id(),true/\\* is\_video\_plane \*/); |
|  | contexts.push\_back(std::move(u\_context)); |
|  | if(is\_i420){ |
|  | auto\* v\_context = skia\_renderer->lock\_set\_for\_external\_use\_->LockResource( |
|  | quad->v\_plane\_resource\_id(),true/\\* is\_video\_plane \*/); |
|  | contexts.push\_back(std::move(v\_context)); |
|  | } |
|  |  |
|  | if(has\_alpha){ |
|  | auto\* a\_context = skia\_renderer->lock\_set\_for\_external\_use\_->LockResource( |
|  | quad->a\_plane\_resource\_id(),true/\\* is\_video\_plane \*/); |
|  | contexts.push\_back(std::move(a\_context)); |
|  | } |
|  |  |
|  | sk\_image\_ = skia\_renderer->skia\_output\_surface\_->MakePromiseSkImageFromYUV( |
|  | std::move(contexts), yuv\_color\_space, dst\_color\_space, has\_alpha); |
|  | LOG\_IF(ERROR,!sk\_image\_)<<"Failed to create the promise sk yuva image."; |
|  | } |
|  |  |
|  | ~ScopedYUVSkImageBuilder()=default; |
|  |  |
|  | constSkImage\* sk\_image()const{return sk\_image\_.get();} |
|  |  |
|  | private: |
|  | std::unique\_ptr<DisplayResourceProvider::ScopedReadLockSkImage> lock\_; |
|  | sk\_sp<SkImage> sk\_image\_; |
|  |  |
|  | DISALLOW\_COPY\_AND\_ASSIGN(ScopedYUVSkImageBuilder); |
|  | }; |
|  |  |
|  | SkiaRenderer::SkiaRenderer(constRendererSettings\* settings, |
|  | OutputSurface\* output\_surface, |
|  | DisplayResourceProvider\* resource\_provider, |
|  | SkiaOutputSurface\* skia\_output\_surface, |
|  | DrawMode mode) |
|  | :DirectRenderer(settings, output\_surface, resource\_provider), |
|  | draw\_mode\_(mode), |
|  | skia\_output\_surface\_(skia\_output\_surface){ |
|  | switch(draw\_mode\_){ |
|  | caseDrawMode::DDL:{ |
|  | DCHECK(skia\_output\_surface\_); |
|  | lock\_set\_for\_external\_use\_.emplace(resource\_provider, |
|  | skia\_output\_surface\_); |
|  | break; |
|  | } |
|  | caseDrawMode::SKPRECORD:{ |
|  | DCHECK(output\_surface\_); |
|  | context\_provider\_ = output\_surface\_->context\_provider(); |
|  | constauto& context\_caps = context\_provider\_->ContextCapabilities(); |
|  | use\_swap\_with\_bounds\_ = context\_caps.swap\_buffers\_with\_bounds; |
|  | if(context\_caps.sync\_query){ |
|  | sync\_queries\_ = |
|  | base::Optional<SyncQueryCollection>(context\_provider\_->ContextGL()); |
|  | } |
|  | } |
|  | } |
|  | } |
|  |  |
|  | SkiaRenderer::~SkiaRenderer()=default; |
|  |  |
|  | classSkiaRenderer::FrameResourceFence:publicResourceFence{ |
|  | public: |
|  | FrameResourceFence()=default; |
|  |  |
|  | // ResourceFence implementation. |
|  | voidSet() override { set\_ =true;} |
|  | boolHasPassed() override {return event\_.IsSignaled();} |
|  |  |
|  | boolWasSet(){return set\_;} |
|  | voidSignal(){ event\_.Signal();} |
|  |  |
|  | private: |
|  | ~FrameResourceFence() override =default; |
|  |  |
|  | // Accessed only from compositor thread. |
|  | bool set\_ =false; |
|  |  |
|  | base::WaitableEvent event\_; |
|  |  |
|  | DISALLOW\_COPY\_AND\_ASSIGN(FrameResourceFence); |
|  | }; |
|  |  |
|  | boolSkiaRenderer::CanPartialSwap(){ |
|  | if(draw\_mode\_ ==DrawMode::DDL) |
|  | return output\_surface\_->capabilities().supports\_post\_sub\_buffer; |
|  |  |
|  | if(draw\_mode\_ !=DrawMode::SKPRECORD) |
|  | returnfalse; |
|  |  |
|  | DCHECK(context\_provider\_); |
|  | if(use\_swap\_with\_bounds\_) |
|  | returnfalse; |
|  |  |
|  | return context\_provider\_->ContextCapabilities().post\_sub\_buffer; |
|  | } |
|  |  |
|  | voidSkiaRenderer::BeginDrawingFrame(){ |
|  | TRACE\_EVENT0("viz","SkiaRenderer::BeginDrawingFrame"); |
|  |  |
|  | DCHECK(!current\_frame\_resource\_fence\_); |
|  |  |
|  | // Copied from GLRenderer. |
|  | scoped\_refptr<ResourceFence> read\_lock\_fence; |
|  | if(sync\_queries\_){ |
|  | read\_lock\_fence = sync\_queries\_->StartNewFrame(); |
|  | current\_frame\_resource\_fence\_ =nullptr; |
|  | }else{ |
|  | current\_frame\_resource\_fence\_ = base::MakeRefCounted<FrameResourceFence>(); |
|  | read\_lock\_fence = current\_frame\_resource\_fence\_; |
|  | } |
|  | resource\_provider\_->SetReadLockFence(read\_lock\_fence.get()); |
|  |  |
|  | #if defined(OS\_ANDROID) |
|  | for(constauto& pass :\*current\_frame()->render\_passes\_in\_draw\_order){ |
|  | for(auto\* quad : pass->quad\_list){ |
|  | for(ResourceId resource\_id : quad->resources) |
|  | resource\_provider\_->InitializePromotionHintRequest(resource\_id); |
|  | } |
|  | } |
|  | #endif |
|  |  |
|  | if(draw\_mode\_ !=DrawMode::SKPRECORD) |
|  | return; |
|  |  |
|  | // Insert WaitSyncTokenCHROMIUM on quad resources prior to drawing the |
|  | // frame, so that drawing can proceed without GL context switching |
|  | // interruptions. |
|  | for(constauto& pass :\*current\_frame()->render\_passes\_in\_draw\_order){ |
|  | for(auto\* quad : pass->quad\_list){ |
|  | for(ResourceId resource\_id : quad->resources) |
|  | resource\_provider\_->WaitSyncToken(resource\_id); |
|  | } |
|  | } |
|  | } |
|  |  |
|  | voidSkiaRenderer::FinishDrawingFrame(){ |
|  | TRACE\_EVENT0("viz","SkiaRenderer::FinishDrawingFrame"); |
|  | if(sync\_queries\_){ |
|  | sync\_queries\_->EndCurrentFrame(); |
|  | } |
|  | current\_frame\_resource\_fence\_ =nullptr; |
|  | current\_canvas\_ =nullptr; |
|  | current\_surface\_ =nullptr; |
|  |  |
|  | swap\_buffer\_rect\_ = current\_frame()->root\_damage\_rect; |
|  |  |
|  | if(use\_swap\_with\_bounds\_) |
|  | swap\_content\_bounds\_ = current\_frame()->root\_content\_bounds; |
|  |  |
|  | // TODO(weiliangc): Remove this once OverlayProcessor schedules overlays. |
|  | if(current\_frame()->output\_surface\_plane){ |
|  | skia\_output\_surface\_->ScheduleOutputSurfaceAsOverlay( |
|  | current\_frame()->output\_surface\_plane.value()); |
|  | } |
|  | ScheduleOverlays(); |
|  | } |
|  |  |
|  | voidSkiaRenderer::SwapBuffers(SwapFrameData swap\_frame\_data){ |
|  | DCHECK(visible\_); |
|  | TRACE\_EVENT0("viz,benchmark","SkiaRenderer::SwapBuffers"); |
|  | OutputSurfaceFrame output\_frame; |
|  | output\_frame.latency\_info = std::move(swap\_frame\_data.latency\_info); |
|  | output\_frame.top\_controls\_visible\_height\_changed = |
|  | swap\_frame\_data.top\_controls\_visible\_height\_changed; |
|  | output\_frame.size = surface\_size\_for\_swap\_buffers(); |
|  | if(use\_swap\_with\_bounds\_){ |
|  | output\_frame.content\_bounds = std::move(swap\_content\_bounds\_); |
|  | }elseif(use\_partial\_swap\_){ |
|  | swap\_buffer\_rect\_.Intersect(gfx::Rect(surface\_size\_for\_swap\_buffers())); |
|  | output\_frame.sub\_buffer\_rect = swap\_buffer\_rect\_; |
|  | }elseif(swap\_buffer\_rect\_.IsEmpty()&& allow\_empty\_swap\_){ |
|  | output\_frame.sub\_buffer\_rect = swap\_buffer\_rect\_; |
|  | } |
|  |  |
|  | switch(draw\_mode\_){ |
|  | caseDrawMode::DDL:{ |
|  | skia\_output\_surface\_->SkiaSwapBuffers(std::move(output\_frame)); |
|  | break; |
|  | } |
|  | caseDrawMode::SKPRECORD:{ |
|  | // write to skp files |
|  | std::string file\_name ="composited-frame.skp"; |
|  | SkFILEWStream file(file\_name.c\_str()); |
|  | DCHECK(file.isValid()); |
|  |  |
|  | auto data = root\_picture\_->serialize(); |
|  | file.write(data->data(), data->size()); |
|  | file.fsync(); |
|  | root\_picture\_ =nullptr; |
|  | root\_recorder\_.reset(); |
|  | } |
|  | } |
|  |  |
|  | swap\_buffer\_rect\_ = gfx::Rect(); |
|  | } |
|  |  |
|  | voidSkiaRenderer::SwapBuffersComplete(){ |
|  | committed\_overlay\_locks\_.clear(); |
|  | std::swap(committed\_overlay\_locks\_, pending\_overlay\_locks\_.front()); |
|  | pending\_overlay\_locks\_.pop\_front(); |
|  | } |
|  |  |
|  | boolSkiaRenderer::FlippedFramebuffer()const{ |
|  | // TODO(weiliangc): Make sure flipped correctly for Windows. |
|  | // (crbug.com/644851) |
|  | returnfalse; |
|  | } |
|  |  |
|  | voidSkiaRenderer::EnsureScissorTestEnabled(){ |
|  | is\_scissor\_enabled\_ =true; |
|  | } |
|  |  |
|  | voidSkiaRenderer::EnsureScissorTestDisabled(){ |
|  | is\_scissor\_enabled\_ =false; |
|  | } |
|  |  |
|  | voidSkiaRenderer::BindFramebufferToOutputSurface(){ |
|  | DCHECK(!output\_surface\_->HasExternalStencilTest()); |
|  |  |
|  | switch(draw\_mode\_){ |
|  | caseDrawMode::DDL:{ |
|  | root\_canvas\_ = skia\_output\_surface\_->BeginPaintCurrentFrame(); |
|  | DCHECK(root\_canvas\_); |
|  | break; |
|  | } |
|  | caseDrawMode::SKPRECORD:{ |
|  | root\_recorder\_ = std::make\_unique<SkPictureRecorder>(); |
|  |  |
|  | current\_recorder\_ = root\_recorder\_.get(); |
|  | current\_picture\_ =&root\_picture\_; |
|  | root\_canvas\_ = root\_recorder\_->beginRecording( |
|  | SkRect::MakeWH(current\_frame()->device\_viewport\_size.width(), |
|  | current\_frame()->device\_viewport\_size.height())); |
|  | break; |
|  | } |
|  | } |
|  |  |
|  | current\_canvas\_ = root\_canvas\_; |
|  | current\_surface\_ = root\_surface\_.get(); |
|  |  |
|  | // For DDL mode, if overdraw feedback is enabled, the root canvas is the nway |
|  | // canvas. |
|  | if(settings\_->show\_overdraw\_feedback && draw\_mode\_ !=DrawMode::DDL){ |
|  | constauto& size = current\_frame()->device\_viewport\_size; |
|  | overdraw\_surface\_ = root\_canvas\_->makeSurface( |
|  | SkImageInfo::MakeA8(size.width(), size.height())); |
|  | nway\_canvas\_ = std::make\_unique<SkNWayCanvas>(size.width(), size.height()); |
|  | overdraw\_canvas\_ = |
|  | std::make\_unique<SkOverdrawCanvas>(overdraw\_surface\_->getCanvas()); |
|  | nway\_canvas\_->addCanvas(overdraw\_canvas\_.get()); |
|  | nway\_canvas\_->addCanvas(root\_canvas\_); |
|  | current\_canvas\_ = nway\_canvas\_.get(); |
|  | } |
|  | } |
|  |  |
|  | voidSkiaRenderer::BindFramebufferToTexture(constRenderPassId render\_pass\_id){ |
|  | auto iter = render\_pass\_backings\_.find(render\_pass\_id); |
|  | DCHECK(render\_pass\_backings\_.end()!= iter); |
|  | // This function is called after AllocateRenderPassResourceIfNeeded, so there |
|  | // should be backing ready. |
|  | RenderPassBacking& backing = iter->second; |
|  | switch(draw\_mode\_){ |
|  | caseDrawMode::DDL:{ |
|  | current\_canvas\_ = skia\_output\_surface\_->BeginPaintRenderPass( |
|  | render\_pass\_id, backing.size, backing.format, backing.generate\_mipmap, |
|  | backing.color\_space.ToSkColorSpace()); |
|  | break; |
|  | } |
|  | caseDrawMode::SKPRECORD:{ |
|  | current\_recorder\_ = backing.recorder.get(); |
|  | current\_picture\_ =&backing.picture; |
|  | current\_canvas\_ = current\_recorder\_->beginRecording( |
|  | SkRect::MakeWH(backing.size.width(), backing.size.height())); |
|  | } |
|  | } |
|  | } |
|  |  |
|  | voidSkiaRenderer::SetScissorTestRect(const gfx::Rect& scissor\_rect){ |
|  | is\_scissor\_enabled\_ =true; |
|  | scissor\_rect\_ = scissor\_rect; |
|  | } |
|  |  |
|  | voidSkiaRenderer::ClearCanvas(SkColor color){ |
|  | if(!current\_canvas\_) |
|  | return; |
|  |  |
|  | if(is\_scissor\_enabled\_){ |
|  | // Limit the clear with the scissor rect. |
|  | SkAutoCanvasRestore autoRestore(current\_canvas\_,true/\\* do\_save \*/); |
|  | current\_canvas\_->clipRect(gfx::RectToSkRect(scissor\_rect\_)); |
|  | current\_canvas\_->clear(color); |
|  | }else{ |
|  | current\_canvas\_->clear(color); |
|  | } |
|  | } |
|  |  |
|  | voidSkiaRenderer::ClearFramebuffer(){ |
|  | if(current\_frame()->current\_render\_pass->has\_transparent\_background){ |
|  | ClearCanvas(SkColorSetARGB(0,0,0,0)); |
|  | }else{ |
|  | #if DCHECK\_IS\_ON() |
|  | // On DEBUG builds, opaque render passes are cleared to blue |
|  | // to easily see regions that were not drawn on the screen. |
|  | ClearCanvas(SkColorSetARGB(255,0,0,255)); |
|  | #endif |
|  | } |
|  | } |
|  |  |
|  | voidSkiaRenderer::PrepareSurfaceForPass( |
|  | SurfaceInitializationMode initialization\_mode, |
|  | const gfx::Rect& render\_pass\_scissor){ |
|  | switch(initialization\_mode){ |
|  | case SURFACE\_INITIALIZATION\_MODE\_PRESERVE: |
|  | EnsureScissorTestDisabled(); |
|  | return; |
|  | case SURFACE\_INITIALIZATION\_MODE\_FULL\_SURFACE\_CLEAR: |
|  | EnsureScissorTestDisabled(); |
|  | ClearFramebuffer(); |
|  | break; |
|  | case SURFACE\_INITIALIZATION\_MODE\_SCISSORED\_CLEAR: |
|  | SetScissorTestRect(render\_pass\_scissor); |
|  | ClearFramebuffer(); |
|  | break; |
|  | } |
|  | } |
|  |  |
|  | voidSkiaRenderer::DoDrawQuad(constDrawQuad\* quad, |
|  | const gfx::QuadF\* draw\_region){ |
|  | if(!current\_canvas\_) |
|  | return; |
|  | TRACE\_EVENT0("viz","SkiaRenderer::DoDrawQuad"); |
|  | gfx::Transform target\_to\_device = |
|  | current\_frame()->window\_matrix \* current\_frame()->projection\_matrix; |
|  | const gfx::Rect\* scissor = is\_scissor\_enabled\_ ?&scissor\_rect\_ :nullptr; |
|  | DrawQuadParams params = |
|  | CalculateDrawQuadParams(target\_to\_device, scissor, quad, draw\_region); |
|  | // The outer DrawQuad will never have RPDQ params |
|  | DrawQuadInternal(quad,/\\* rpdq \*/nullptr,&params); |
|  | } |
|  |  |
|  | voidSkiaRenderer::DrawQuadInternal(constDrawQuad\* quad, |
|  | constDrawRPDQParams\* rpdq\_params, |
|  | DrawQuadParams\* params){ |
|  | if(MustFlushBatchedQuads(quad, rpdq\_params,\*params)){ |
|  | FlushBatchedQuads(); |
|  | } |
|  |  |
|  | switch(quad->material){ |
|  | caseDrawQuad::Material::kDebugBorder: |
|  | // DebugBorders draw directly into the device space, so are not compatible |
|  | // with image filters, so should never have been promoted as a bypass quad |
|  | DCHECK(rpdq\_params ==nullptr); |
|  | DrawDebugBorderQuad(DebugBorderDrawQuad::MaterialCast(quad), params); |
|  | break; |
|  | caseDrawQuad::Material::kPictureContent: |
|  | // PictureQuads represent a collection of drawn elements that are |
|  | // dynamically rasterized by Skia; bypassing a RenderPass to redraw the |
|  | // N elements doesn't make much sense. |
|  | DCHECK(rpdq\_params ==nullptr); |
|  | DrawPictureQuad(PictureDrawQuad::MaterialCast(quad), params); |
|  | break; |
|  | caseDrawQuad::Material::kRenderPass: |
|  | // RPDQ should only ever be encountered as a top-level quad, not when |
|  | // bypassing another renderpass |
|  | DCHECK(rpdq\_params ==nullptr); |
|  | DrawRenderPassQuad(RenderPassDrawQuad::MaterialCast(quad), params); |
|  | break; |
|  | caseDrawQuad::Material::kSolidColor: |
|  | DrawSolidColorQuad(SolidColorDrawQuad::MaterialCast(quad), rpdq\_params, |
|  | params); |
|  | break; |
|  | caseDrawQuad::Material::kStreamVideoContent: |
|  | DrawStreamVideoQuad(StreamVideoDrawQuad::MaterialCast(quad), rpdq\_params, |
|  | params); |
|  | break; |
|  | caseDrawQuad::Material::kTextureContent: |
|  | DrawTextureQuad(TextureDrawQuad::MaterialCast(quad), rpdq\_params, params); |
|  | break; |
|  | caseDrawQuad::Material::kTiledContent: |
|  | DrawTileDrawQuad(TileDrawQuad::MaterialCast(quad), rpdq\_params, params); |
|  | break; |
|  | caseDrawQuad::Material::kYuvVideoContent: |
|  | DrawYUVVideoQuad(YUVVideoDrawQuad::MaterialCast(quad), rpdq\_params, |
|  | params); |
|  | break; |
|  | caseDrawQuad::Material::kInvalid: |
|  | DrawUnsupportedQuad(quad, rpdq\_params, params); |
|  | NOTREACHED(); |
|  | break; |
|  | caseDrawQuad::Material::kVideoHole: |
|  | // VideoHoleDrawQuad should only be used by Cast, and should |
|  | // have been replaced by cast-specific OverlayProcessor before |
|  | // reach here. In non-cast build, an untrusted render could send such |
|  | // Quad and the quad would then reach here unexpectedly. Therefore |
|  | // we should skip NOTREACHED() so an untrusted render is not capable |
|  | // of causing a crash. |
|  | DrawUnsupportedQuad(quad, rpdq\_params, params); |
|  | break; |
|  | default: |
|  | // If we've reached here, it's a new quad type that needs a |
|  | // dedicated implementation |
|  | DrawUnsupportedQuad(quad, rpdq\_params, params); |
|  | NOTREACHED(); |
|  | break; |
|  | } |
|  | } |
|  |  |
|  | voidSkiaRenderer::PrepareCanvas( |
|  | const base::Optional<gfx::Rect>& scissor\_rect, |
|  | const base::Optional<gfx::RRectF>& rounded\_corner\_bounds, |
|  | const gfx::Transform\* cdt){ |
|  | // Scissor is applied in the device space (CTM == I) and since no changes |
|  | // to the canvas persist, CTM should already be the identity |
|  | DCHECK(current\_canvas\_->getTotalMatrix()==SkMatrix::I()); |
|  |  |
|  | if(scissor\_rect.has\_value()){ |
|  | current\_canvas\_->clipRect(gfx::RectToSkRect(\*scissor\_rect)); |
|  | } |
|  |  |
|  | if(rounded\_corner\_bounds.has\_value()) |
|  | current\_canvas\_->clipRRect(SkRRect(\*rounded\_corner\_bounds),true/\\* AA \*/); |
|  |  |
|  | if(cdt){ |
|  | SkMatrix m; |
|  | gfx::TransformToFlattenedSkMatrix(\*cdt,&m); |
|  | current\_canvas\_->concat(m); |
|  | } |
|  | } |
|  |  |
|  | voidSkiaRenderer::PrepareCanvasForRPDQ(constDrawRPDQParams& rpdq\_params, |
|  | DrawQuadParams\* params){ |
|  | // Clip to the filter bounds prior to saving the layer, which has been |
|  | // constructed to contain the actual filtered contents (visually no |
|  | // clipping effect, but lets Skia minimize internal layer size). |
|  | bool aa = params->aa\_flags !=SkCanvas::kNone\_QuadAAFlags; |
|  | current\_canvas\_->clipRect(gfx::RectToSkRect(rpdq\_params.filter\_bounds), aa); |
|  |  |
|  | SkPaint layer\_paint = params->paint(); |
|  | // The layer always consumes the opacity, but its blend mode depends on if |
|  | // it was initialized with backdrop content or not. |
|  | params->opacity =1.f; |
|  | if(rpdq\_params.backdrop\_filter){ |
|  | layer\_paint.setBlendMode(SkBlendMode::kSrcOver); |
|  | }else{ |
|  | params->blend\_mode =SkBlendMode::kSrcOver; |
|  | } |
|  |  |
|  | if(rpdq\_params.color\_filter){ |
|  | layer\_paint.setColorFilter(rpdq\_params.color\_filter); |
|  | }elseif(rpdq\_params.image\_filter){ |
|  | layer\_paint.setImageFilter(rpdq\_params.image\_filter); |
|  | } |
|  |  |
|  | // Canocalize the backdrop bounds rrect type; if there's no backdrop filter or |
|  | // filter bounds, this will be empty. If it's a rect or rrect, we must work |
|  | // around Skia's background filter auto-expansion. If it's an rrect, we must |
|  | // also clear out the rounded corners after filtering. |
|  | gfx::RRectF::Type backdrop\_bounds\_type = gfx::RRectF::Type::kEmpty; |
|  | if(rpdq\_params.backdrop\_filter && |
|  | rpdq\_params.backdrop\_filter\_bounds.has\_value()){ |
|  | backdrop\_bounds\_type = rpdq\_params.backdrop\_filter\_bounds->GetType(); |
|  | } |
|  |  |
|  | // Initially the backdrop filter fills the entire rect; if we draw less than |
|  | // that we need to clear the excess. |
|  | bool post\_backdrop\_filter\_clear\_needed = params->draw\_region.has\_value(); |
|  |  |
|  | // Explicitly crop the input and the output to the backdrop bounds; this is |
|  | // required for the backdrop-filter spec. |
|  | sk\_sp<SkImageFilter> backdrop\_filter = rpdq\_params.backdrop\_filter; |
|  | if(backdrop\_bounds\_type != gfx::RRectF::Type::kEmpty){ |
|  | DCHECK(backdrop\_filter); |
|  |  |
|  | gfx::Rect crop\_rect = |
|  | gfx::ToEnclosingRect(rpdq\_params.backdrop\_filter\_bounds->rect()); |
|  | SkIRect sk\_crop\_rect = gfx::RectToSkIRect(crop\_rect); |
|  | // Offsetting (0,0) does nothing to the actual image, but is the most |
|  | // convenient way to embed the crop rect into the filter DAG. |
|  | // TODO(michaelludwig) - Remove this once Skia doesn't always auto-expand |
|  | sk\_sp<SkImageFilter> crop = |
|  | SkImageFilters::Offset(0.0f,0.0f,nullptr,&sk\_crop\_rect); |
|  | backdrop\_filter =SkImageFilters::Compose( |
|  | crop,SkImageFilters::Compose(std::move(backdrop\_filter), crop)); |
|  | // Update whether or not a post-filter clear is needed (crop didn't |
|  | // completely match bounds) |
|  | post\_backdrop\_filter\_clear\_needed \|= |
|  | backdrop\_bounds\_type != gfx::RRectF::Type::kRect \|\| |
|  | gfx::RectF(crop\_rect)!= rpdq\_params.backdrop\_filter\_bounds->rect(); |
|  | } |
|  |  |
|  | SkRect bounds = gfx::RectFToSkRect(rpdq\_params.bypass\_clip.has\_value() |
|  | ?\*rpdq\_params.bypass\_clip |
|  | : params->visible\_rect); |
|  | current\_canvas\_->saveLayer(SkCanvas::SaveLayerRec( |
|  | &bounds,&layer\_paint, backdrop\_filter.get(), |
|  | rpdq\_params.mask\_image.get(),&rpdq\_params.mask\_to\_quad\_matrix,0)); |
|  |  |
|  | // If we have backdrop filtered content (and not transparent black like with |
|  | // regular render passes), we have to clear out the parts of the layer that |
|  | // shouldn't show the backdrop |
|  | if(backdrop\_filter && post\_backdrop\_filter\_clear\_needed){ |
|  | current\_canvas\_->save(); |
|  | if(rpdq\_params.backdrop\_filter\_bounds.has\_value()){ |
|  | current\_canvas\_->clipRRect(SkRRect(\*rpdq\_params.backdrop\_filter\_bounds), |
|  | SkClipOp::kDifference, aa); |
|  | } |
|  | if(params->draw\_region.has\_value()){ |
|  | SkPath clipPath; |
|  | clipPath.addPoly(params->draw\_region->points,4,true/\\* close \*/); |
|  | if(rpdq\_params.bypass\_transform.has\_value()){ |
|  | clipPath.transform(\*rpdq\_params.bypass\_transform); |
|  | } |
|  | current\_canvas\_->clipPath(clipPath,SkClipOp::kDifference, aa); |
|  | } |
|  | current\_canvas\_->clear(SK\_ColorTRANSPARENT); |
|  | current\_canvas\_->restore(); |
|  | } |
|  | } |
|  |  |
|  | voidSkiaRenderer::PreparePaintOrCanvasForRPDQ( |
|  | constDrawRPDQParams& rpdq\_params, |
|  | DrawQuadParams\* params, |
|  | SkPaint\* paint){ |
|  | // When the draw call accepts an SkPaint, some of the rpdq effects are more |
|  | // efficient to store on the paint instead of making an explicit layer in |
|  | // the canvas. But there are several requirements in order for the order of |
|  | // operations to be consistent with what RenderPasses require: |
|  | // 1\. Backdrop filtering always requires a layer. |
|  | // 2\. A complex image filter needs a layer if there is a mask, since Skia |
|  | // applies the mask filter before the paint's image filter. |
|  | // 3\. The content bypassing the renderpass needs to be clipped before the |
|  | // image filter is evaluated. |
|  | bool needs\_bypass\_clip = rpdq\_params.needs\_bypass\_clip(params->visible\_rect); |
|  | bool needs\_save\_layer =false; |
|  | if(rpdq\_params.backdrop\_filter) |
|  | needs\_save\_layer =true; |
|  | elseif(rpdq\_params.has\_complex\_image\_filter()) |
|  | needs\_save\_layer = rpdq\_params.mask\_image \|\| needs\_bypass\_clip; |
|  |  |
|  | if(needs\_save\_layer){ |
|  | PrepareCanvasForRPDQ(rpdq\_params, params); |
|  | // Sync the content's paint with the updated \|params\| |
|  | paint->setAlphaf(params->opacity); |
|  | paint->setBlendMode(params->blend\_mode); |
|  | }else{ |
|  | // At this point, the image filter and/or color filter can be set on the |
|  | // paint. If there is a mask image, it can be converted to a mask shader. |
|  | DCHECK(!rpdq\_params.backdrop\_filter); |
|  | if(rpdq\_params.color\_filter){ |
|  | // Use the color filter directly, instead of the image filter; since color |
|  | // filters are applied before masks, this could be combined with a mask |
|  | if(paint->getColorFilter()){ |
|  | paint->setColorFilter( |
|  | rpdq\_params.color\_filter->makeComposed(paint->refColorFilter())); |
|  | }else{ |
|  | paint->setColorFilter(rpdq\_params.color\_filter); |
|  | } |
|  | DCHECK(paint->getColorFilter()); |
|  | }elseif(rpdq\_params.image\_filter){ |
|  | // Store the image filter on the paint, but since this effect is applied |
|  | // last it's not compatible with masks as a shader |
|  | DCHECK(!rpdq\_params.mask\_image); |
|  | if(params->opacity !=1.f){ |
|  | // Apply opacity as the last step of image filter so it is uniform |
|  | // across any overlapping content produced by the image filters. |
|  | paint->setImageFilter(SkColorFilterImageFilter::Make( |
|  | MakeOpacityFilter(params->opacity,nullptr), |
|  | rpdq\_params.image\_filter)); |
|  | paint->setAlphaf(1.f); |
|  | params->opacity =1.f; |
|  | }else{ |
|  | paint->setImageFilter(rpdq\_params.image\_filter); |
|  | } |
|  | } |
|  |  |
|  | // This is not an else-if since the color filter image filter can be |
|  | // combined with the mask filter correctly. |
|  | if(rpdq\_params.mask\_image){ |
|  | // The mask shader is evaluated in the bypass'ed quad's local coordinate |
|  | // space, so must update the shader matrix to still sample the image in |
|  | // the RP coordinate space. |
|  | SkMatrix local\_matrix =SkMatrix::I(); |
|  | if(rpdq\_params.bypass\_transform.has\_value()){ |
|  | bool inverted = rpdq\_params.bypass\_transform->invert(&local\_matrix); |
|  | // Invertibility was a requirement for being bypassable. |
|  | DCHECK(inverted); |
|  | } |
|  | local\_matrix.preConcat(rpdq\_params.mask\_to\_quad\_matrix); |
|  |  |
|  | auto mask\_filter =SkShaderMaskFilter::Make( |
|  | rpdq\_params.mask\_image->makeShader(&local\_matrix)); |
|  | // Confirm that the paint didn't already have a mask filter, and that it's |
|  | // captured properly afterwards on the paint. |
|  | DCHECK(!paint->getMaskFilter()); |
|  | paint->setMaskFilter(std::move(mask\_filter)); |
|  | DCHECK(paint->getMaskFilter()); |
|  | } |
|  | } |
|  |  |
|  | // Whether or not we saved a layer, clip the bypassed RenderPass's content |
|  | if(needs\_bypass\_clip){ |
|  | current\_canvas\_->clipRect(gfx::RectFToSkRect(\*rpdq\_params.bypass\_clip), |
|  | params->aa\_flags !=SkCanvas::kNone\_QuadAAFlags); |
|  | } |
|  | } |
|  |  |
|  | voidSkiaRenderer::PrepareColorOrCanvasForRPDQ( |
|  | constDrawRPDQParams& rpdq\_params, |
|  | DrawQuadParams\* params, |
|  | SkColor\* content\_color){ |
|  | // When the draw call only takes a color and not an SkPaint, rpdq params |
|  | // with just a color filter can be handled directly. Otherwise, the rpdq |
|  | // params must use a layer on the canvas. |
|  | bool needs\_save\_layer = rpdq\_params.has\_complex\_image\_filter()\|\| |
|  | rpdq\_params.backdrop\_filter \|\| rpdq\_params.mask\_image; |
|  | if(needs\_save\_layer){ |
|  | PrepareCanvasForRPDQ(rpdq\_params, params); |
|  | }elseif(rpdq\_params.color\_filter){ |
|  | // At this point, the RPDQ effect is at most a color filter, so it can |
|  | // modify \|content\_color\| directly. |
|  | \*content\_color = rpdq\_params.color\_filter->filterColor(\*content\_color); |
|  | } |
|  |  |
|  | // Even if the color filter image filter was applied to the content color |
|  | // directly (so no explicit save layer), the draw may need to be clipped to |
|  | // the output rect of the renderpass it is bypassing. |
|  | if(rpdq\_params.needs\_bypass\_clip(params->visible\_rect)){ |
|  | current\_canvas\_->clipRect(gfx::RectFToSkRect(\*rpdq\_params.bypass\_clip), |
|  | params->aa\_flags !=SkCanvas::kNone\_QuadAAFlags); |
|  | } |
|  | } |
|  |  |
|  | SkiaRenderer::DrawQuadParamsSkiaRenderer::CalculateDrawQuadParams( |
|  | const gfx::Transform& target\_to\_device, |
|  | const gfx::Rect\* scissor\_rect, |
|  | constDrawQuad\* quad, |
|  | const gfx::QuadF\* draw\_region)const{ |
|  | DrawQuadParams params( |
|  | target\_to\_device \* quad->shared\_quad\_state->quad\_to\_target\_transform, |
|  | gfx::RectF(quad->visible\_rect),SkCanvas::kNone\_QuadAAFlags, |
|  | quad->shared\_quad\_state->blend\_mode, quad->shared\_quad\_state->opacity, |
|  | GetFilterQuality(quad), draw\_region); |
|  |  |
|  | params.content\_device\_transform.FlattenTo2d(); |
|  |  |
|  | // Respect per-quad setting overrides as highest priority setting |
|  | if(!IsAAForcedOff(quad)){ |
|  | if(settings\_->force\_antialiasing){ |
|  | // This setting makes the entire draw AA, so don't bother checking edges |
|  | params.aa\_flags =SkCanvas::kAll\_QuadAAFlags; |
|  | }elseif(settings\_->allow\_antialiasing){ |
|  | params.aa\_flags =GetRectilinearEdgeFlags(quad); |
|  | if(draw\_region && params.aa\_flags !=SkCanvas::kNone\_QuadAAFlags){ |
|  | // Turn off interior edges' AA from the BSP splitting |
|  | GetClippedEdgeFlags(quad,&params.aa\_flags,&\*params.draw\_region); |
|  | } |
|  | } |
|  | } |
|  |  |
|  | if(!quad->ShouldDrawWithBlending()){ |
|  | // The quad layer is src-over with 1.0 opacity and its needs\_blending flag |
|  | // has been set to false. However, even if the layer's opacity is 1.0, the |
|  | // contents may not be (e.g. png or a color with alpha). |
|  | if(quad->shared\_quad\_state->are\_contents\_opaque){ |
|  | // Visually, this is the same as kSrc but Skia is faster with SrcOver |
|  | params.blend\_mode =SkBlendMode::kSrcOver; |
|  | }else{ |
|  | // Replaces dst contents with the new color (e.g. no blending); this is |
|  | // just as fast as srcover when there's no AA, but is slow when coverage |
|  | // must be taken into account. |
|  | params.blend\_mode =SkBlendMode::kSrc; |
|  | } |
|  | params.opacity =1.f; |
|  | } |
|  |  |
|  | // Applying the scissor explicitly means avoiding a clipRect() call and |
|  | // allows more quads to be batched together in a DrawEdgeAAImageSet call |
|  | if(scissor\_rect){ |
|  | if(CanExplicitlyScissor(quad, draw\_region, |
|  | params.content\_device\_transform)){ |
|  | ApplyExplicitScissor(quad,\*scissor\_rect, params.content\_device\_transform, |
|  | &params.aa\_flags,&params.visible\_rect); |
|  | params.vis\_tex\_coords = params.visible\_rect; |
|  | }else{ |
|  | params.scissor\_rect =\*scissor\_rect; |
|  | } |
|  | } |
|  |  |
|  | // Determine final rounded rect clip geometry. We transform it from target |
|  | // space to window space to make batching and canvas preparation easier |
|  | // (otherwise we'd have to separate those two matrices in the CDT). |
|  | if(ShouldApplyRoundedCorner(quad)){ |
|  | // Transform by the window and projection matrix to go from target to |
|  | // device space, which should always be a scale+translate. |
|  | SkRRect corner\_bounds = |
|  | SkRRect(quad->shared\_quad\_state->rounded\_corner\_bounds); |
|  | SkMatrix to\_device; |
|  | gfx::TransformToFlattenedSkMatrix(target\_to\_device,&to\_device); |
|  |  |
|  | SkRRect device\_bounds; |
|  | bool success = corner\_bounds.transform(to\_device,&device\_bounds); |
|  | // Since to\_device should just be scale+translate, transform always succeeds |
|  | DCHECK(success); |
|  | if(!device\_bounds.isEmpty()){ |
|  | params.rounded\_corner\_bounds.emplace(device\_bounds); |
|  | } |
|  | } |
|  |  |
|  | return params; |
|  | } |
|  |  |
|  | boolSkiaRenderer::CanExplicitlyScissor( |
|  | constDrawQuad\* quad, |
|  | const gfx::QuadF\* draw\_region, |
|  | const gfx::Transform& contents\_device\_transform)const{ |
|  | // PICTURE\_CONTENT is not like the others, since it is executing a list of |
|  | // draw calls into the canvas. |
|  | if(quad->material ==DrawQuad::Material::kPictureContent) |
|  | returnfalse; |
|  | // Intersection with scissor and a quadrilateral is not necessarily a quad, |
|  | // so don't complicate things |
|  | if(draw\_region) |
|  | returnfalse; |
|  |  |
|  | // This is slightly different than |
|  | // gfx::Transform::IsPositiveScaleAndTranslation in that it also allows zero |
|  | // scales. This is because in the common orthographic case the z scale is 0. |
|  | if(!contents\_device\_transform.IsScaleOrTranslation()) |
|  | returnfalse; |
|  |  |
|  | if(quad->material ==DrawQuad::Material::kRenderPass){ |
|  | // If the renderpass has filters, the filters may modify the effective |
|  | // geometry beyond the quad's visible\_rect, so it's not safe to pre-clip. |
|  | auto pass\_id =RenderPassDrawQuad::MaterialCast(quad)->render\_pass\_id; |
|  | if(FiltersForPass(pass\_id)\|\|BackdropFiltersForPass(pass\_id)) |
|  | returnfalse; |
|  | } |
|  |  |
|  | return contents\_device\_transform.matrix().get(0,0)>=0.0&& |
|  | contents\_device\_transform.matrix().get(1,1)>=0.0&& |
|  | contents\_device\_transform.matrix().get(2,2)>=0.0; |
|  | } |
|  |  |
|  | constDrawQuad\*SkiaRenderer::CanPassBeDrawnDirectly(constRenderPass\* pass){ |
|  | // TODO(michaelludwig) - For now, this only supports opaque, src-over quads |
|  | // with invertible transforms and simple content (image or color only). |
|  | // Can only collapse a single tile quad. |
|  | if(pass->quad\_list.size()!=1) |
|  | returnnullptr; |
|  |  |
|  | // If it there are supposed to be mipmaps, the renderpass must exist |
|  | if(pass->generate\_mipmap) |
|  | returnnullptr; |
|  |  |
|  | constDrawQuad\* quad =\*pass->quad\_list.BackToFrontBegin(); |
|  | // For simplicity in their draw implementations, debug borders, picture quads, |
|  | // and nested render passes cannot bypass a render pass |
|  | // (their draw functions do not accept DrawRPDQParams either). |
|  | if(quad->material ==DrawQuad::Material::kRenderPass \|\| |
|  | quad->material ==DrawQuad::Material::kDebugBorder \|\| |
|  | quad->material ==DrawQuad::Material::kPictureContent) |
|  | returnnullptr; |
|  |  |
|  | if(quad->material ==DrawQuad::Material::kTextureContent){ |
|  | // Per-vertex opacities complicate bypassing the RP and alpha blending the |
|  | // texture with image filters, so punt under that rare circumstance. |
|  | constTextureDrawQuad\* tex =TextureDrawQuad::MaterialCast(quad); |
|  | if(tex->vertex\_opacity\[0\]<1.f\|\| tex->vertex\_opacity\[1\]<1.f\|\| |
|  | tex->vertex\_opacity\[2\]<1.f\|\| tex->vertex\_opacity\[3\]<1.f){ |
|  | returnnullptr; |
|  | } |
|  | } |
|  |  |
|  | // In order to concatenate the bypass'ed quads transform with RP itself, it |
|  | // needs to be invertible. |
|  | if(!quad->shared\_quad\_state->quad\_to\_target\_transform.IsInvertible()) |
|  | returnnullptr; |
|  |  |
|  | // A renderpass normally draws its content into a transparent destination, |
|  | // using the quad's blend mode, then that result is later drawn into the |
|  | // real dst with the RP's blend mode. In order to bypass the RP and draw |
|  | // correctly, CalculateBypassParams must be able to reason about the quad's |
|  | // blend mode. |
|  | if(!IsPorterDuffBlendMode(quad->shared\_quad\_state->blend\_mode)) |
|  | returnnullptr; |
|  | // All Porter-Duff blending with transparent black should fall into one of |
|  | // these two categories: |
|  | DCHECK(RenderPassPreservesContent(quad->shared\_quad\_state->blend\_mode)\|\| |
|  | RenderPassRemainsTransparent(quad->shared\_quad\_state->blend\_mode)); |
|  |  |
|  | // The content must not have any rrect clipping, since skia\_renderer applies |
|  | // the rrect in device space, and in this case, the bypass quad's device space |
|  | // is the RP's buffer. |
|  | // TODO(michaelludwig) - If this becomes a bottleneck, we can track the |
|  | // bypass rrect separately and update PrepareCanvasForRDQP to apply the |
|  | // additional clip. |
|  | if(ShouldApplyRoundedCorner(quad)) |
|  | returnnullptr; |
|  |  |
|  | // The quad type knows how to apply RPDQ filters, and the quad settings can |
|  | // be merged into the RPDQs settings in CalculateBypassParams. |
|  | return quad; |
|  | } |
|  |  |
|  | SkiaRenderer::BypassModeSkiaRenderer::CalculateBypassParams( |
|  | constDrawQuad\* bypass\_quad, |
|  | DrawRPDQParams\* rpdq\_params, |
|  | DrawQuadParams\* params)const{ |
|  | // Depending on bypass\_quad's blend mode, its content may be irrelevant |
|  | if(RenderPassRemainsTransparent( |
|  | bypass\_quad->shared\_quad\_state->blend\_mode)){ |
|  | // NOTE: this uses the pass's blend mode since this refers to the final draw |
|  | // of the render pass itself |
|  | if(TransparentBlackAffectsOutput(params->blend\_mode)){ |
|  | returnBypassMode::kDrawTransparentQuad; |
|  | }else{ |
|  | returnBypassMode::kSkip; |
|  | } |
|  | } |
|  | // If we made it here, the bypass blend mode would have just preserved the |
|  | // bypass quad's content, so we can draw it directly using the render pass's |
|  | // blend mode instead. |
|  | DCHECK( |
|  | RenderPassPreservesContent(bypass\_quad->shared\_quad\_state->blend\_mode)); |
|  |  |
|  | // The bypass quad will be drawn directly, so update \|params\| and |
|  | // \|rpdq\_params\| to reflect the change of coordinate system and merge settings |
|  | // between the inner and outer quads. |
|  | SkMatrix rpdq\_to\_bypass; |
|  | SkMatrix bypass\_to\_rpdq; |
|  | gfx::TransformToFlattenedSkMatrix( |
|  | bypass\_quad->shared\_quad\_state->quad\_to\_target\_transform, |
|  | &bypass\_to\_rpdq); |
|  | bool inverted = bypass\_to\_rpdq.invert(&rpdq\_to\_bypass); |
|  | // Invertibility was a requirement for being bypassable. |
|  | DCHECK(inverted); |
|  |  |
|  | if(params->draw\_region.has\_value()){ |
|  | // The draw region was determined by the RPDQ's geometry, so map the |
|  | // quadrilateral to the bypass'ed quad's coordinate space so that BSP |
|  | // splitting is still respected. |
|  | rpdq\_to\_bypass.mapPoints(params->draw\_region->points,4); |
|  | } |
|  |  |
|  | // Compute draw params for the bypass quad from scratch, but since the |
|  | // bypass\_quad would have originally been drawn into the RP, the |
|  | // target\_to\_device transform is the full transform of the RPDQ. Must also |
|  | // include the RP's output rect as part of the scissor rect, since it would |
|  | // have been clipped to the edges of the RP's offscreen buffer normally. |
|  | DrawQuadParams bypass\_params =CalculateDrawQuadParams( |
|  | gfx::Transform()/\\* identity \*/,nullptr, bypass\_quad,nullptr); |
|  |  |
|  | // \|params\| already holds the correct \|draw\_region\|, but must be updated to |
|  | // use the bypassed transform and geometry |
|  | rpdq\_params->bypass\_transform = bypass\_to\_rpdq; |
|  | rpdq\_params->bypass\_clip = params->visible\_rect; |
|  | // NOTE: params \|content\_device\_transform\| remains that of the RPDQ to prepare |
|  | // the canvas' CTM to match what any image filters require. The above |
|  | // bypass\_transform is then applied when drawing so that these updated |
|  | // coordinates are correctly transformed to device space. |
|  | params->visible\_rect = bypass\_params.visible\_rect; |
|  | params->vis\_tex\_coords = bypass\_params.vis\_tex\_coords; |
|  |  |
|  | // Combine anti-aliasing policy (use AND so that any draw\_region clipping |
|  | // is preserved). |
|  | params->aa\_flags &= bypass\_params.aa\_flags; |
|  |  |
|  | // Blending will use the top-level RPDQ blend mode, but factor in the |
|  | // content's opacity as well, since that would have normally been baked into |
|  | // the RP's buffer. |
|  | params->opacity \*= bypass\_params.opacity; |
|  |  |
|  | // Take the highest quality filter, since this single draw will reflect the |
|  | // filtering decisions made both when drawing into the RP and when drawing the |
|  | // RP results itself. |
|  | if(bypass\_params.filter\_quality > params->filter\_quality) |
|  | params->filter\_quality = bypass\_params.filter\_quality; |
|  |  |
|  | // Rounded corner bounds are in device space, which gets tricky when bypassing |
|  | // the device that the RP would have represented |
|  | DCHECK(!bypass\_params.rounded\_corner\_bounds.has\_value()); |
|  | returnBypassMode::kDrawBypassQuad; |
|  | } |
|  |  |
|  | SkCanvas::ImageSetEntrySkiaRenderer::MakeEntry( |
|  | constSkImage\* image, |
|  | int matrix\_index, |
|  | constDrawQuadParams& params)const{ |
|  | returnSkCanvas::ImageSetEntry( |
|  | {sk\_ref\_sp(image), gfx::RectFToSkRect(params.vis\_tex\_coords), |
|  | gfx::RectFToSkRect(params.visible\_rect), matrix\_index, params.opacity, |
|  | params.aa\_flags, params.draw\_region.has\_value()}); |
|  | } |
|  |  |
|  | SkCanvas::SrcRectConstraintSkiaRenderer::ResolveTextureConstraints( |
|  | constSkImage\* image, |
|  | const gfx::RectF& valid\_texel\_bounds, |
|  | DrawQuadParams\* params)const{ |
|  | if(params->aa\_flags ==SkCanvas::kNone\_QuadAAFlags && |
|  | params->filter\_quality == kNone\_SkFilterQuality){ |
|  | // Non-AA and no bilinear filtering so rendering won't filter outside the |
|  | // provided texture coordinates. |
|  | returnSkCanvas::kFast\_SrcRectConstraint; |
|  | } |
|  |  |
|  | // Resolve texture coordinates against the valid content area of the image |
|  | SkCanvas::SrcRectConstraint constraint = |
|  | GetTextureConstraint(image, params->vis\_tex\_coords, valid\_texel\_bounds); |
|  |  |
|  | // Skia clamps to the provided texture coordinates, not the content\_area. If |
|  | // there is a mismatch, have to update the draw params to account for the new |
|  | // constraint |
|  | if(constraint ==SkCanvas::kFast\_SrcRectConstraint \|\| |
|  | valid\_texel\_bounds == params->vis\_tex\_coords){ |
|  | return constraint; |
|  | } |
|  |  |
|  | // To get \|valid\_texel\_bounds\| as the constraint, it must be sent as the tex |
|  | // coords. To draw the right shape, store \|visible\_rect\| as the \|draw\_region\| |
|  | // and change the visible rect so that the mapping from \|visible\_rect\| to |
|  | // \|valid\_texel\_bounds\| causes \|draw\_region\| to map to original |
|  | // \|vis\_tex\_coords\| |
|  | if(!params->draw\_region.has\_value()){ |
|  | params->draw\_region.emplace(gfx::QuadF(params->visible\_rect)); |
|  | } |
|  |  |
|  | // Preserve the src-to-dst transformation for the padded texture coords |
|  | SkMatrix src\_to\_dst =SkMatrix::MakeRectToRect( |
|  | gfx::RectFToSkRect(params->vis\_tex\_coords), |
|  | gfx::RectFToSkRect(params->visible\_rect),SkMatrix::kFill\_ScaleToFit); |
|  | params->visible\_rect = gfx::SkRectToRectF( |
|  | src\_to\_dst.mapRect(gfx::RectFToSkRect(valid\_texel\_bounds))); |
|  | params->vis\_tex\_coords = valid\_texel\_bounds; |
|  |  |
|  | returnSkCanvas::kStrict\_SrcRectConstraint; |
|  | } |
|  |  |
|  | boolSkiaRenderer::MustFlushBatchedQuads(constDrawQuad\* new\_quad, |
|  | constDrawRPDQParams\* rpdq\_params, |
|  | constDrawQuadParams& params)const{ |
|  | if(batched\_quads\_.empty()) |
|  | returnfalse; |
|  |  |
|  | // If \|new\_quad\| is the bypass quad for a renderpass with filters, it must be |
|  | // drawn by itself, regardless of if it could otherwise would've been batched. |
|  | if(rpdq\_params) |
|  | returntrue; |
|  |  |
|  | if(new\_quad->material !=DrawQuad::Material::kRenderPass && |
|  | new\_quad->material !=DrawQuad::Material::kStreamVideoContent && |
|  | new\_quad->material !=DrawQuad::Material::kTextureContent && |
|  | new\_quad->material !=DrawQuad::Material::kTiledContent) |
|  | returntrue; |
|  |  |
|  | if(batched\_quad\_state\_.blend\_mode != params.blend\_mode \|\| |
|  | batched\_quad\_state\_.filter\_quality != params.filter\_quality) |
|  | returntrue; |
|  |  |
|  | if(batched\_quad\_state\_.scissor\_rect != params.scissor\_rect){ |
|  | returntrue; |
|  | } |
|  |  |
|  | if(batched\_quad\_state\_.rounded\_corner\_bounds != |
|  | params.rounded\_corner\_bounds){ |
|  | returntrue; |
|  | } |
|  |  |
|  | returnfalse; |
|  | } |
|  |  |
|  | voidSkiaRenderer::AddQuadToBatch(constSkImage\* image, |
|  | const gfx::RectF& valid\_texel\_bounds, |
|  | DrawQuadParams\* params){ |
|  | SkCanvas::SrcRectConstraint constraint = |
|  | ResolveTextureConstraints(image, valid\_texel\_bounds, params); |
|  | // Last check for flushing the batch, since constraint can't be known until |
|  | // the last minute. |
|  | if(!batched\_quads\_.empty()&& batched\_quad\_state\_.constraint != constraint){ |
|  | FlushBatchedQuads(); |
|  | } |
|  |  |
|  | // Configure batch state if it's the first |
|  | if(batched\_quads\_.empty()){ |
|  | batched\_quad\_state\_.scissor\_rect = params->scissor\_rect; |
|  | batched\_quad\_state\_.rounded\_corner\_bounds = params->rounded\_corner\_bounds; |
|  | batched\_quad\_state\_.blend\_mode = params->blend\_mode; |
|  | batched\_quad\_state\_.filter\_quality = params->filter\_quality; |
|  | batched\_quad\_state\_.constraint = constraint; |
|  | } |
|  | DCHECK(batched\_quad\_state\_.constraint == constraint); |
|  |  |
|  | // Add entry, with optional clip quad and shared transform |
|  | if(params->draw\_region.has\_value()){ |
|  | for(int i =0; i <4;++i){ |
|  | batched\_draw\_regions\_.push\_back(params->draw\_region->points\[i\]); |
|  | } |
|  | } |
|  |  |
|  | SkMatrix m; |
|  | gfx::TransformToFlattenedSkMatrix(params->content\_device\_transform,&m); |
|  | std::vector<SkMatrix>& cdts = batched\_cdt\_matrices\_; |
|  | if(cdts.empty()\|\| cdts\[cdts.size()-1\]!= m){ |
|  | cdts.push\_back(m); |
|  | } |
|  | int matrix\_index = cdts.size()-1; |
|  |  |
|  | batched\_quads\_.push\_back(MakeEntry(image, matrix\_index,\*params)); |
|  | } |
|  |  |
|  | voidSkiaRenderer::FlushBatchedQuads(){ |
|  | TRACE\_EVENT0("viz","SkiaRenderer::FlushBatchedQuads"); |
|  |  |
|  | SkAutoCanvasRestore acr(current\_canvas\_,true/\\* do\_save \*/); |
|  | PrepareCanvas(batched\_quad\_state\_.scissor\_rect, |
|  | batched\_quad\_state\_.rounded\_corner\_bounds,nullptr); |
|  |  |
|  | SkPaint paint; |
|  | paint.setFilterQuality(batched\_quad\_state\_.filter\_quality); |
|  | paint.setBlendMode(batched\_quad\_state\_.blend\_mode); |
|  | current\_canvas\_->experimental\_DrawEdgeAAImageSet( |
|  | &batched\_quads\_.front(), batched\_quads\_.size(), |
|  | batched\_draw\_regions\_.data(),&batched\_cdt\_matrices\_.front(),&paint, |
|  | batched\_quad\_state\_.constraint); |
|  |  |
|  | batched\_quads\_.clear(); |
|  | batched\_draw\_regions\_.clear(); |
|  | batched\_cdt\_matrices\_.clear(); |
|  | } |
|  |  |
|  | voidSkiaRenderer::DrawColoredQuad(SkColor color, |
|  | constDrawRPDQParams\* rpdq\_params, |
|  | DrawQuadParams\* params){ |
|  | DCHECK(batched\_quads\_.empty()); |
|  | TRACE\_EVENT0("viz","SkiaRenderer::DrawColoredQuad"); |
|  |  |
|  | SkAutoCanvasRestore acr(current\_canvas\_,true/\\* do\_save \*/); |
|  | PrepareCanvas(params->scissor\_rect, params->rounded\_corner\_bounds, |
|  | &params->content\_device\_transform); |
|  |  |
|  | if(rpdq\_params){ |
|  | // This will modify the provided content color as needed for the RP effects, |
|  | // or it will make an explicit save layer on the current canvas |
|  | PrepareColorOrCanvasForRPDQ(\*rpdq\_params, params,&color); |
|  | if(rpdq\_params->bypass\_transform.has\_value()){ |
|  | // Concatenate the bypass'ed quad's transform after all the RPDQ state |
|  | // has been pushed to the canvas. |
|  | current\_canvas\_->concat(\*rpdq\_params->bypass\_transform); |
|  | } |
|  | } |
|  |  |
|  | // PrepareCanvasForRPDQ will have updated params->opacity and blend\_mode to |
|  | // account for the layer applying those effects. |
|  | color =SkColorSetA(color, params->opacity \*SkColorGetA(color)); |
|  | constSkPoint\* draw\_region = |
|  | params->draw\_region.has\_value()? params->draw\_region->points :nullptr; |
|  |  |
|  | SkColor4f color4f =SkColor4f::FromColor(color); |
|  | float sdr\_white\_level = current\_frame()->sdr\_white\_level; |
|  | if(sdr\_white\_level != gfx::ColorSpace::kDefaultSDRWhiteLevel){ |
|  | // SkColor is always sRGB. Use skcms to linearize, scale, and re-encode |
|  | constfloat scale\_factor = |
|  | sdr\_white\_level / gfx::ColorSpace::kDefaultSDRWhiteLevel; |
|  | constauto\* srgb\_to\_linear = skcms\_sRGB\_TransferFunction(); |
|  | constauto\* linear\_to\_srgb = skcms\_sRGB\_Inverse\_TransferFunction(); |
|  |  |
|  | for(int c =0; c <3;++c){ |
|  | color4f\[c\]= skcms\_TransferFunction\_eval( |
|  | linear\_to\_srgb, scale\_factor \* skcms\_TransferFunction\_eval( |
|  | srgb\_to\_linear, color4f\[c\])); |
|  | } |
|  | } |
|  |  |
|  | current\_canvas\_->experimental\_DrawEdgeAAQuad( |
|  | gfx::RectFToSkRect(params->visible\_rect), draw\_region, |
|  | static\_cast<SkCanvas::QuadAAFlags>(params->aa\_flags), color4f, |
|  | params->blend\_mode); |
|  | } |
|  |  |
|  | voidSkiaRenderer::DrawSingleImage(constSkImage\* image, |
|  | const gfx::RectF& valid\_texel\_bounds, |
|  | constDrawRPDQParams\* rpdq\_params, |
|  | SkPaint\* paint, |
|  | DrawQuadParams\* params){ |
|  | DCHECK(batched\_quads\_.empty()); |
|  | TRACE\_EVENT0("viz","SkiaRenderer::DrawSingleImage"); |
|  |  |
|  | SkAutoCanvasRestore acr(current\_canvas\_,true/\\* do\_save \*/); |
|  | PrepareCanvas(params->scissor\_rect, params->rounded\_corner\_bounds, |
|  | &params->content\_device\_transform); |
|  |  |
|  | int matrix\_index =-1; |
|  | constSkMatrix\* bypass\_transform =nullptr; |
|  | if(rpdq\_params){ |
|  | // This will modify the provided content paint as needed for the RP effects, |
|  | // or it will make an explicit save layer on the current canvas |
|  | PreparePaintOrCanvasForRPDQ(\*rpdq\_params, params, paint); |
|  | if(rpdq\_params->bypass\_transform.has\_value()){ |
|  | // Incorporate the bypass transform, but unlike for solid color quads, do |
|  | // not modify the SkCanvas's CTM. This is because the RPDQ's filters may |
|  | // have been optimally placed on the SkPaint of the draw, which means the |
|  | // canvas' transform must match that of the RenderPass. The pre-CTM matrix |
|  | // of the image set entry can be used instead to modify the drawn geometry |
|  | // without impacting the filter's coordinate space. |
|  | bypass\_transform =&(\*rpdq\_params->bypass\_transform); |
|  | matrix\_index =0; |
|  | } |
|  | } |
|  |  |
|  | // At this point, the params' opacity should be handled by \|paint\| (either |
|  | // as its alpha or in a color filter), or in an image filter from the RPDQ, |
|  | // or in the saved layer for the RPDQ. Set opacity to 1 to ensure the image |
|  | // set entry does not doubly-apply the opacity then. |
|  | params->opacity =1.f; |
|  |  |
|  | SkCanvas::SrcRectConstraint constraint = |
|  | ResolveTextureConstraints(image, valid\_texel\_bounds, params); |
|  |  |
|  | // Use -1 for matrix index since the cdt is set on the canvas. |
|  | SkCanvas::ImageSetEntry entry =MakeEntry(image, matrix\_index,\*params); |
|  | constSkPoint\* draw\_region = |
|  | params->draw\_region.has\_value()? params->draw\_region->points :nullptr; |
|  | current\_canvas\_->experimental\_DrawEdgeAAImageSet( |
|  | &entry,1, draw\_region, bypass\_transform, paint, constraint); |
|  | } |
|  |  |
|  | voidSkiaRenderer::DrawDebugBorderQuad(constDebugBorderDrawQuad\* quad, |
|  | DrawQuadParams\* params){ |
|  | DCHECK(batched\_quads\_.empty()); |
|  |  |
|  | SkAutoCanvasRestore acr(current\_canvas\_,true/\\* do\_save \*/); |
|  | // We need to apply the matrix manually to have pixel-sized stroke width. |
|  | PrepareCanvas(params->scissor\_rect, params->rounded\_corner\_bounds,nullptr); |
|  | SkMatrix cdt; |
|  | gfx::TransformToFlattenedSkMatrix(params->content\_device\_transform,&cdt); |
|  |  |
|  | SkPath path; |
|  | if(params->draw\_region.has\_value()){ |
|  | path.addPoly(params->draw\_region->points,4,true/\\* close \*/); |
|  | }else{ |
|  | path.addRect(gfx::RectFToSkRect(params->visible\_rect)); |
|  | } |
|  | path.transform(cdt); |
|  |  |
|  | SkPaint paint = params->paint(); |
|  | paint.setColor(quad->color);// Must correct alpha afterwards |
|  | paint.setAlphaf(params->opacity \* paint.getAlphaf()); |
|  | paint.setStyle(SkPaint::kStroke\_Style); |
|  | paint.setStrokeJoin(SkPaint::kMiter\_Join); |
|  | paint.setStrokeWidth(quad->width); |
|  | current\_canvas\_->drawPath(path, paint); |
|  | } |
|  |  |
|  | voidSkiaRenderer::DrawPictureQuad(constPictureDrawQuad\* quad, |
|  | DrawQuadParams\* params){ |
|  | DCHECK(batched\_quads\_.empty()); |
|  | TRACE\_EVENT0("viz","SkiaRenderer::DrawPictureQuad"); |
|  |  |
|  | // If the layer is transparent or needs a non-SrcOver blend mode, saveLayer |
|  | // must be used so that the display list is drawn into a transient image and |
|  | // then blended as a single layer at the end. |
|  | constbool needs\_transparency = |
|  | params->opacity <1.f\|\| params->blend\_mode !=SkBlendMode::kSrcOver; |
|  | constbool disable\_image\_filtering = |
|  | disable\_picture\_quad\_image\_filtering\_ \|\| |
|  | params->filter\_quality == kNone\_SkFilterQuality; |
|  |  |
|  | SkAutoCanvasRestore acr(current\_canvas\_,true/\\* do\_save \*/); |
|  | PrepareCanvas(params->scissor\_rect, params->rounded\_corner\_bounds, |
|  | &params->content\_device\_transform); |
|  |  |
|  | // Unlike other quads which draw visible\_rect or draw\_region as their geometry |
|  | // these represent the valid windows of content to show for the display list, |
|  | // so they need to be used as a clip in Skia. |
|  | SkRect visible\_rect = gfx::RectFToSkRect(params->visible\_rect); |
|  | SkPaint paint = params->paint(); |
|  | if(params->draw\_region.has\_value()){ |
|  | SkPath clip; |
|  | clip.addPoly(params->draw\_region->points,4,true/\\* close \*/); |
|  | current\_canvas\_->clipPath(clip, paint.isAntiAlias()); |
|  | }else{ |
|  | current\_canvas\_->clipRect(visible\_rect, paint.isAntiAlias()); |
|  | } |
|  |  |
|  | if(needs\_transparency){ |
|  | // Use the DrawQuadParams' paint for the layer, since that will affect the |
|  | // final draw of the backing image. |
|  | current\_canvas\_->saveLayer(&visible\_rect,&paint); |
|  | } |
|  |  |
|  | SkCanvas\* raster\_canvas = current\_canvas\_; |
|  | base::Optional<skia::OpacityFilterCanvas> opacity\_canvas; |
|  | if(disable\_image\_filtering){ |
|  | // TODO(vmpstr): Fold this canvas into playback and have raster source |
|  | // accept a set of settings on playback that will determine which canvas to |
|  | // apply. (http://crbug.com/594679) |
|  | // saveLayer applies the opacity, this filter is only used for quality |
|  | // overriding in the display list, hence the fixed 1.f for alpha. |
|  | opacity\_canvas.emplace(raster\_canvas,1.f, disable\_image\_filtering); |
|  | raster\_canvas =&\*opacity\_canvas; |
|  | } |
|  |  |
|  | // Treat all subnormal values as zero for performance. |
|  | cc::ScopedSubnormalFloatDisabler disabler; |
|  |  |
|  | raster\_canvas->concat(SkMatrix::MakeRectToRect( |
|  | gfx::RectFToSkRect(quad->tex\_coord\_rect), gfx::RectToSkRect(quad->rect), |
|  | SkMatrix::kFill\_ScaleToFit)); |
|  |  |
|  | raster\_canvas->translate(-quad->content\_rect.x(),-quad->content\_rect.y()); |
|  | raster\_canvas->clipRect(gfx::RectToSkRect(quad->content\_rect)); |
|  | raster\_canvas->scale(quad->contents\_scale, quad->contents\_scale); |
|  | quad->display\_item\_list->Raster(raster\_canvas); |
|  | } |
|  |  |
|  | voidSkiaRenderer::DrawSolidColorQuad(constSolidColorDrawQuad\* quad, |
|  | constDrawRPDQParams\* rpdq\_params, |
|  | DrawQuadParams\* params){ |
|  | DrawColoredQuad(quad->color, rpdq\_params, params); |
|  | } |
|  |  |
|  | voidSkiaRenderer::DrawStreamVideoQuad(constStreamVideoDrawQuad\* quad, |
|  | constDrawRPDQParams\* rpdq\_params, |
|  | DrawQuadParams\* params){ |
|  | DCHECK(!MustFlushBatchedQuads(quad, rpdq\_params,\*params)); |
|  |  |
|  | ScopedSkImageBuilder builder(this, quad->resource\_id(), |
|  | kUnpremul\_SkAlphaType); |
|  | constSkImage\* image = builder.sk\_image(); |
|  | if(!image) |
|  | return; |
|  |  |
|  | gfx::RectF uv\_rect = gfx::ScaleRect( |
|  | gfx::BoundingRect(quad->uv\_top\_left, quad->uv\_bottom\_right), |
|  | image->width(), image->height()); |
|  | params->vis\_tex\_coords = cc::MathUtil::ScaleRectProportional( |
|  | uv\_rect, gfx::RectF(quad->rect), params->visible\_rect); |
|  |  |
|  | // Use provided resource size if not empty, otherwise use the full image size |
|  | // as the content area |
|  | gfx::RectF valid\_texel\_bounds = |
|  | quad->resource\_size\_in\_pixels().IsEmpty() |
|  | ? gfx::RectF(image->width(), image->height()) |
|  | : gfx::RectF(gfx::SizeF(quad->resource\_size\_in\_pixels())); |
|  |  |
|  | if(rpdq\_params){ |
|  | SkPaint paint = params->paint(); |
|  | DrawSingleImage(image, valid\_texel\_bounds, rpdq\_params,&paint, params); |
|  | }else{ |
|  | AddQuadToBatch(image, valid\_texel\_bounds, params); |
|  | } |
|  | } |
|  |  |
|  | voidSkiaRenderer::DrawTextureQuad(constTextureDrawQuad\* quad, |
|  | constDrawRPDQParams\* rpdq\_params, |
|  | DrawQuadParams\* params){ |
|  | ScopedSkImageBuilder builder( |
|  | this, quad->resource\_id(), |
|  | quad->premultiplied\_alpha ? kPremul\_SkAlphaType : kUnpremul\_SkAlphaType, |
|  | quad->y\_flipped ? kBottomLeft\_GrSurfaceOrigin : kTopLeft\_GrSurfaceOrigin); |
|  | constSkImage\* image = builder.sk\_image(); |
|  | if(!image) |
|  | return; |
|  | gfx::RectF uv\_rect = gfx::ScaleRect( |
|  | gfx::BoundingRect(quad->uv\_top\_left, quad->uv\_bottom\_right), |
|  | image->width(), image->height()); |
|  | params->vis\_tex\_coords = cc::MathUtil::ScaleRectProportional( |
|  | uv\_rect, gfx::RectF(quad->rect), params->visible\_rect); |
|  |  |
|  | // Use provided resource size if not empty, otherwise use the full image size |
|  | // as the content area |
|  | gfx::RectF valid\_texel\_bounds = |
|  | quad->resource\_size\_in\_pixels().IsEmpty() |
|  | ? gfx::RectF(image->width(), image->height()) |
|  | : gfx::RectF(gfx::SizeF(quad->resource\_size\_in\_pixels())); |
|  |  |
|  | // There are two scenarios where a texture quad cannot be put into a batch: |
|  | // 1\. It needs to be blended with a constant background color. |
|  | // 2\. The vertex opacities are not all 1s. |
|  | bool blend\_background = |
|  | quad->background\_color != SK\_ColorTRANSPARENT &&!image->isOpaque(); |
|  | bool vertex\_alpha = |
|  | quad->vertex\_opacity\[0\]<1.f\|\| quad->vertex\_opacity\[1\]<1.f\|\| |
|  | quad->vertex\_opacity\[2\]<1.f\|\| quad->vertex\_opacity\[3\]<1.f; |
|  |  |
|  | if(!blend\_background &&!vertex\_alpha &&!rpdq\_params){ |
|  | // This is a simple texture draw and can go into the batching system |
|  | DCHECK(!MustFlushBatchedQuads(quad, rpdq\_params,\*params)); |
|  | AddQuadToBatch(image, valid\_texel\_bounds, params); |
|  | return; |
|  | } |
|  | // This needs a color filter for background blending and/or a mask filter |
|  | // to simulate the vertex opacity, which requires configuring a full SkPaint |
|  | // and is incompatible with anything batched, but since MustFlushBatchedQuads |
|  | // was optimistic for TextureQuad's, we're responsible for flushing now. |
|  | if(!batched\_quads\_.empty()) |
|  | FlushBatchedQuads(); |
|  |  |
|  | SkPaint paint = params->paint(); |
|  | float quad\_alpha; |
|  | if(rpdq\_params){ |
|  | // The added color filters for background blending will not apply the |
|  | // layer's opacity, but make sure there's no vertex\_alpha since |
|  | // CanPassBeDrawnDirectly() should have caught that case. |
|  | DCHECK(!vertex\_alpha); |
|  | quad\_alpha =1.f; |
|  | }else{ |
|  | // We will entirely handle the quad's opacity with the mask or color filter |
|  | quad\_alpha = params->opacity; |
|  | params->opacity =1.f; |
|  | } |
|  |  |
|  | if(vertex\_alpha){ |
|  | // If they are all the same value, combine it with the overall opacity, |
|  | // otherwise use a mask filter to emulate vertex opacity interpolation |
|  | if(quad->vertex\_opacity\[0\]== quad->vertex\_opacity\[1\]&& |
|  | quad->vertex\_opacity\[0\]== quad->vertex\_opacity\[2\]&& |
|  | quad->vertex\_opacity\[0\]== quad->vertex\_opacity\[3\]){ |
|  | quad\_alpha \*= quad->vertex\_opacity\[0\]; |
|  | }else{ |
|  | // The only occurrences of non-constant vertex opacities come from unit |
|  | // tests and src/chrome/browser/android/compositor/decoration\_title.cc, |
|  | // but they always produce the effect of a linear alpha gradient. |
|  | // All signs indicate point order is \[BL, TL, TR, BR\] |
|  | SkPoint gradient\_pts\[2\]; |
|  | if(quad->vertex\_opacity\[0\]== quad->vertex\_opacity\[1\]&& |
|  | quad->vertex\_opacity\[2\]== quad->vertex\_opacity\[3\]){ |
|  | // Left to right gradient |
|  | float y = |
|  | params->visible\_rect.y()+0.5f\* params->visible\_rect.height(); |
|  | gradient\_pts\[0\]={params->visible\_rect.x(), y}; |
|  | gradient\_pts\[1\]={params->visible\_rect.right(), y}; |
|  | }elseif(quad->vertex\_opacity\[0\]== quad->vertex\_opacity\[3\]&& |
|  | quad->vertex\_opacity\[1\]== quad->vertex\_opacity\[2\]){ |
|  | // Top to bottom gradient |
|  | float x = |
|  | params->visible\_rect.x()+0.5f\* params->visible\_rect.width(); |
|  | gradient\_pts\[0\]={x, params->visible\_rect.y()}; |
|  | gradient\_pts\[1\]={x, params->visible\_rect.bottom()}; |
|  | }else{ |
|  | // Not sure how to emulate |
|  | NOTIMPLEMENTED(); |
|  | return; |
|  | } |
|  |  |
|  | float a1 = quad->vertex\_opacity\[0\]\* quad\_alpha; |
|  | float a2 = quad->vertex\_opacity\[2\]\* quad\_alpha; |
|  | SkColor gradient\_colors\[2\]={SkColor4f({a1, a1, a1, a1}).toSkColor(), |
|  | SkColor4f({a2, a2, a2, a2}).toSkColor()}; |
|  | sk\_sp<SkShader> gradient =SkGradientShader::MakeLinear( |
|  | gradient\_pts, gradient\_colors,nullptr,2,SkTileMode::kClamp); |
|  | paint.setMaskFilter(SkShaderMaskFilter::Make(std::move(gradient))); |
|  | // shared quad opacity was folded into the gradient, so this will shorten |
|  | // any color filter chain needed for background blending |
|  | quad\_alpha =1.f; |
|  | } |
|  | } |
|  |  |
|  | // From gl\_renderer, the final src color will be |
|  | // vertexAlpha \* (textureColor + backgroundColor \* (1 - textureAlpha)), where |
|  | // vertexAlpha is the quad's alpha \* interpolated per-vertex alpha |
|  | if(blend\_background){ |
|  | // Add a color filter that does DstOver blending between texture and the |
|  | // background color. Then, modulate by quad's opacity \*after\* blending. |
|  | sk\_sp<SkColorFilter> cf = |
|  | SkColorFilters::Blend(quad->background\_color,SkBlendMode::kDstOver); |
|  | if(quad\_alpha <1.f){ |
|  | cf =MakeOpacityFilter(quad\_alpha, std::move(cf)); |
|  | quad\_alpha =1.f; |
|  | DCHECK(cf); |
|  | } |
|  | paint.setColorFilter(std::move(cf)); |
|  | } |
|  |  |
|  | if(!rpdq\_params){ |
|  | // Reset the paint's alpha, since it started as params.opacity and that |
|  | // is now applied outside of the paint's alpha. |
|  | paint.setAlphaf(quad\_alpha); |
|  | } |
|  |  |
|  | DrawSingleImage(image, valid\_texel\_bounds, rpdq\_params,&paint, params); |
|  | } |
|  |  |
|  | voidSkiaRenderer::DrawTileDrawQuad(constTileDrawQuad\* quad, |
|  | constDrawRPDQParams\* rpdq\_params, |
|  | DrawQuadParams\* params){ |
|  | DCHECK(!MustFlushBatchedQuads(quad, rpdq\_params,\*params)); |
|  | // \|resource\_provider\_\| can be NULL in resourceless software draws, which |
|  | // should never produce tile quads in the first place. |
|  | DCHECK(resource\_provider\_); |
|  | ScopedSkImageBuilder builder( |
|  | this, quad->resource\_id(), |
|  | quad->is\_premultiplied ? kPremul\_SkAlphaType : kUnpremul\_SkAlphaType); |
|  | constSkImage\* image = builder.sk\_image(); |
|  | if(!image) |
|  | return; |
|  |  |
|  | params->vis\_tex\_coords = cc::MathUtil::ScaleRectProportional( |
|  | quad->tex\_coord\_rect, gfx::RectF(quad->rect), params->visible\_rect); |
|  | // When a tile is at the right or bottom edge of the entire tiled area, its |
|  | // images won't be fully filled so use the unclipped texture coords. On |
|  | // interior tiles or left/top tiles, the image has been filled with |
|  | // overlapping content so the entire image is valid for sampling. |
|  | gfx::RectF valid\_texel\_bounds(gfx::SizeF(quad->texture\_size)); |
|  | if(quad->IsRightEdge()){ |
|  | // Restrict the width to match far side of texture coords |
|  | valid\_texel\_bounds.set\_width(quad->tex\_coord\_rect.right()); |
|  | } |
|  | if(quad->IsBottomEdge()){ |
|  | // Restrict the height to match far side of texture coords |
|  | valid\_texel\_bounds.set\_height(quad->tex\_coord\_rect.bottom()); |
|  | } |
|  |  |
|  | if(rpdq\_params){ |
|  | SkPaint paint = params->paint(); |
|  | DrawSingleImage(image, valid\_texel\_bounds, rpdq\_params,&paint, params); |
|  | }else{ |
|  | AddQuadToBatch(image, valid\_texel\_bounds, params); |
|  | } |
|  | } |
|  |  |
|  | voidSkiaRenderer::DrawYUVVideoQuad(constYUVVideoDrawQuad\* quad, |
|  | constDrawRPDQParams\* rpdq\_params, |
|  | DrawQuadParams\* params){ |
|  | // Since YUV quads always use a color filter, they require a complex skPaint |
|  | // that precludes batching. If this changes, we could add YUV quads that don't |
|  | // require a filter to the batch instead of drawing one at a time. |
|  | DCHECK(batched\_quads\_.empty()); |
|  | if(draw\_mode\_ !=DrawMode::DDL){ |
|  | NOTIMPLEMENTED(); |
|  | return; |
|  | } |
|  |  |
|  | gfx::ColorSpace src\_color\_space = quad->video\_color\_space; |
|  | // Invalid or unspecified color spaces should be treated as REC709. |
|  | if(!src\_color\_space.IsValid()) |
|  | src\_color\_space = gfx::ColorSpace::CreateREC709(); |
|  |  |
|  | // We might modify \|dst\_color\_space\| to be something other than the |
|  | // destination color space for the frame. The generated SkColorFilter does the |
|  | // real color space adjustment. To avoid having skia also try to adjust the |
|  | // color space we lie and say the SkImage destination color space is always |
|  | // the same as the rest of the frame. Otherwise the two color space |
|  | // adjustments combined will produce the wrong result. |
|  | const gfx::ColorSpace& frame\_color\_space = |
|  | current\_frame()->current\_render\_pass->color\_space; |
|  | gfx::ColorSpace dst\_color\_space = frame\_color\_space; |
|  |  |
|  | #if defined(OS\_WIN) |
|  | // Force sRGB output on Windows for overlay candidate video quads to match |
|  | // DirectComposition behavior in case these switch between overlays and |
|  | // compositing. See https://crbug.com/811118 for details. |
|  | // Currently if HDR is supported, OverlayProcessor doesn't promote HDR video |
|  | // frame as overlay candidate. So it's unnecessary to worry about the |
|  | // compositing-overlay switch here. In addition drawing a HDR video using sRGB |
|  | // can cancel the advantages of HDR. |
|  | if(supports\_dc\_layers\_ &&!src\_color\_space.IsHDR()&& |
|  | resource\_provider\_->IsOverlayCandidate(quad->y\_plane\_resource\_id())){ |
|  | DCHECK(resource\_provider\_->IsOverlayCandidate(quad->u\_plane\_resource\_id())); |
|  | dst\_color\_space = gfx::ColorSpace::CreateSRGB(); |
|  | } |
|  | #endif |
|  |  |
|  | sk\_sp<SkColorFilter> color\_filter = |
|  | GetColorFilter(src\_color\_space, dst\_color\_space, quad->resource\_offset, |
|  | quad->resource\_multiplier); |
|  |  |
|  | DCHECK(resource\_provider\_); |
|  | ScopedYUVSkImageBuilder builder( |
|  | this, quad, frame\_color\_space.ToSkColorSpace(),!!color\_filter); |
|  | constSkImage\* image = builder.sk\_image(); |
|  | if(!image) |
|  | return; |
|  |  |
|  | params->vis\_tex\_coords = cc::MathUtil::ScaleRectProportional( |
|  | quad->ya\_tex\_coord\_rect, gfx::RectF(quad->rect), params->visible\_rect); |
|  |  |
|  | SkPaint paint = params->paint(); |
|  | if(color\_filter) |
|  | paint.setColorFilter(color\_filter); |
|  |  |
|  | // Use provided, unclipped texture coordinates as the content area, which will |
|  | // force coord clamping unless the geometry was clipped, or they span the |
|  | // entire YUV image. |
|  | DrawSingleImage(image, quad->ya\_tex\_coord\_rect, rpdq\_params,&paint, params); |
|  | } |
|  |  |
|  | voidSkiaRenderer::DrawUnsupportedQuad(constDrawQuad\* quad, |
|  | constDrawRPDQParams\* rpdq\_params, |
|  | DrawQuadParams\* params){ |
|  | #ifdef NDEBUG |
|  | DrawColoredQuad(SK\_ColorWHITE, rpdq\_params, params); |
|  | #else |
|  | DrawColoredQuad(SK\_ColorMAGENTA, rpdq\_params, params); |
|  | #endif |
|  | } |
|  |  |
|  | voidSkiaRenderer::ScheduleOverlays(){ |
|  | pending\_overlay\_locks\_.emplace\_back(); |
|  | if(current\_frame()->overlay\_list.empty()) |
|  | return; |
|  |  |
|  | #if defined(OS\_ANDROID) |
|  | #if DCHECK\_IS\_ON() |
|  | if(!output\_surface\_->capabilities().supports\_surfaceless) |
|  | DCHECK\_EQ(current\_frame()->overlay\_list.size(),1u); |
|  | #endif |
|  | auto& locks = pending\_overlay\_locks\_.back(); |
|  | std::vector<gpu::SyncToken> sync\_tokens; |
|  | for(auto& overlay : current\_frame()->overlay\_list){ |
|  | // Resources will be unlocked after the next SwapBuffers() is completed. |
|  | locks.emplace\_back(resource\_provider\_, overlay.resource\_id); |
|  | auto& lock = locks.back(); |
|  |  |
|  | // Sync tokens ensure the texture to be overlaid is available before |
|  | // scheduling it for display. |
|  | if(lock.sync\_token().HasData()) |
|  | sync\_tokens.push\_back(lock.sync\_token()); |
|  |  |
|  | overlay.mailbox = lock.mailbox(); |
|  | DCHECK(!overlay.mailbox.IsZero()); |
|  | } |
|  | skia\_output\_surface\_->ScheduleOverlays( |
|  | std::move(current\_frame()->overlay\_list), std::move(sync\_tokens)); |
|  | #elif defined(OS\_WIN) |
|  | auto& locks = pending\_overlay\_locks\_.back(); |
|  | std::vector<gpu::SyncToken> sync\_tokens; |
|  | for(auto& dc\_layer\_overlay : current\_frame()->overlay\_list){ |
|  | for(size\_t i =0; i <DCLayerOverlay::kNumResources;++i){ |
|  | ResourceId resource\_id = dc\_layer\_overlay.resources\[i\]; |
|  | if(resource\_id == kInvalidResourceId) |
|  | break; |
|  |  |
|  | // Resources will be unlocked after the next SwapBuffers() is completed. |
|  | locks.emplace\_back(resource\_provider\_, resource\_id); |
|  | auto& lock = locks.back(); |
|  |  |
|  | // Sync tokens ensure the texture to be overlaid is available before |
|  | // scheduling it for display. |
|  | if(lock.sync\_token().HasData()) |
|  | sync\_tokens.push\_back(lock.sync\_token()); |
|  |  |
|  | dc\_layer\_overlay.mailbox\[i\]= lock.mailbox(); |
|  | } |
|  | DCHECK(!dc\_layer\_overlay.mailbox\[0\].IsZero()); |
|  | } |
|  | skia\_output\_surface\_->ScheduleOverlays( |
|  | std::move(current\_frame()->overlay\_list), std::move(sync\_tokens)); |
|  | #elif defined(OS\_MACOSX)\|\| defined(USE\_OZONE) |
|  | NOTIMPLEMENTED\_LOG\_ONCE(); |
|  | #else |
|  | // For platforms doesn't support overlays, the current\_frame()->overlay\_list |
|  | // should be empty, and here should not be reached. |
|  | NOTREACHED(); |
|  | #endif |
|  | } |
|  |  |
|  | sk\_sp<SkColorFilter>SkiaRenderer::GetColorFilter(const gfx::ColorSpace& src, |
|  | const gfx::ColorSpace& dst, |
|  | float resource\_offset, |
|  | float resource\_multiplier){ |
|  | gfx::ColorSpace adjusted\_src = src; |
|  | float sdr\_white\_level = current\_frame()->sdr\_white\_level; |
|  | if(src.IsValid()&&!src.IsHDR()&& |
|  | sdr\_white\_level != gfx::ColorSpace::kDefaultSDRWhiteLevel){ |
|  | adjusted\_src = src.GetScaledColorSpace( |
|  | sdr\_white\_level / gfx::ColorSpace::kDefaultSDRWhiteLevel); |
|  | } |
|  |  |
|  | std::unique\_ptr<SkRuntimeColorFilterFactory>& factory = |
|  | color\_filter\_cache\_\[dst\]\[adjusted\_src\]; |
|  | if(!factory){ |
|  | std::unique\_ptr<gfx::ColorTransform> transform = |
|  | gfx::ColorTransform::NewColorTransform( |
|  | adjusted\_src, dst, gfx::ColorTransform::Intent::INTENT\_PERCEPTUAL); |
|  | // TODO(backer): Support lookup table transforms (e.g. |
|  | // COLOR\_CONVERSION\_MODE\_LUT). |
|  | if(!transform->CanGetShaderSource()) |
|  | returnnullptr; |
|  |  |
|  | constchar\* hdr = R"( |
|  | layout(ctype=float) uniform half offset; |
|  | layout(ctype=float) uniform half multiplier; |
|  |  |
|  | void main(inout half4 color){ |
|  | // un-premultiply alpha |
|  | if(color.a >0) |
|  | color.rgb /= color.a; |
|  |  |
|  | color.rgb -= offset; |
|  | color.rgb \*= multiplier; |
|  | )"; |
|  | constchar\* ftr = R"( |
|  | // premultiply alpha |
|  | color.rgb \*= color.a; |
|  | } |
|  | )"; |
|  |  |
|  | std::string shader = hdr + transform->GetSkShaderSource()+ ftr; |
|  |  |
|  | factory.reset(newSkRuntimeColorFilterFactory( |
|  | SkString(shader.c\_str(), shader.size()))); |
|  | } |
|  |  |
|  | YUVInput input; |
|  | input.offset = resource\_offset; |
|  | input.multiplier = resource\_multiplier; |
|  | sk\_sp<SkData> data =SkData::MakeWithCopy(&input,sizeof(input)); |
|  |  |
|  | return factory->make(std::move(data)); |
|  | } |
|  |  |
|  | SkiaRenderer::DrawRPDQParamsSkiaRenderer::CalculateRPDQParams( |
|  | constRenderPassDrawQuad\* quad, |
|  | DrawQuadParams\* params){ |
|  | DrawRPDQParams rpdq\_params(params->visible\_rect); |
|  |  |
|  | // Prepare mask. |
|  | ResourceId mask\_resource\_id = quad->mask\_resource\_id(); |
|  | ScopedSkImageBuilder mask\_image\_builder(this, mask\_resource\_id); |
|  | constSkImage\* mask\_image = mask\_image\_builder.sk\_image(); |
|  | DCHECK\_EQ(!!mask\_resource\_id,!!mask\_image); |
|  | if(mask\_image){ |
|  | rpdq\_params.mask\_image = sk\_ref\_sp(mask\_image); |
|  |  |
|  | // Scale normalized uv rect into absolute texel coordinates. |
|  | SkRect mask\_rect = gfx::RectFToSkRect( |
|  | gfx::ScaleRect(quad->mask\_uv\_rect, quad->mask\_texture\_size.width(), |
|  | quad->mask\_texture\_size.height())); |
|  | // Map to full quad rect so that mask coordinates don't change with clipping |
|  | rpdq\_params.mask\_to\_quad\_matrix =SkMatrix::MakeRectToRect( |
|  | mask\_rect, gfx::RectToSkRect(quad->rect),SkMatrix::kFill\_ScaleToFit); |
|  | } |
|  |  |
|  | const cc::FilterOperations\* filters =FiltersForPass(quad->render\_pass\_id); |
|  | const cc::FilterOperations\* backdrop\_filters = |
|  | BackdropFiltersForPass(quad->render\_pass\_id); |
|  | // Early out if there are no filters to convert to SkImageFilters |
|  | if(!filters &&!backdrop\_filters){ |
|  | return rpdq\_params; |
|  | } |
|  |  |
|  | // Calculate local matrix that's shared by filters and backdrop\_filters |
|  | SkMatrix local\_matrix; |
|  | local\_matrix.setTranslate(quad->filters\_origin.x(), quad->filters\_origin.y()); |
|  | local\_matrix.postScale(quad->filters\_scale.x(), quad->filters\_scale.y()); |
|  |  |
|  | gfx::SizeF filter\_size(quad->rect.width(), quad->rect.height()); |
|  |  |
|  | // Convert CC image filters into a SkImageFilter root node |
|  | if(filters){ |
|  | DCHECK(!filters->IsEmpty()); |
|  | auto paint\_filter = |
|  | cc::RenderSurfaceFilters::BuildImageFilter(\*filters, filter\_size); |
|  | auto sk\_filter = paint\_filter ? paint\_filter->cached\_sk\_filter\_ :nullptr; |
|  |  |
|  | if(sk\_filter){ |
|  | // Update the filter bounds based to account for how the image filters |
|  | // grow or expand the area touched by drawing. |
|  | rpdq\_params.filter\_bounds = |
|  | filters->MapRect(rpdq\_params.filter\_bounds, local\_matrix); |
|  |  |
|  | // If after applying the filter we would be clipped out, skip the draw. |
|  | gfx::Rect clip\_rect = quad->shared\_quad\_state->clip\_rect; |
|  | if(clip\_rect.IsEmpty()){ |
|  | clip\_rect = current\_draw\_rect\_; |
|  | } |
|  | const gfx::Transform& transform = |
|  | quad->shared\_quad\_state->quad\_to\_target\_transform; |
|  | gfx::QuadF clip\_quad = gfx::QuadF(gfx::RectF(clip\_rect)); |
|  | gfx::QuadF local\_clip = |
|  | cc::MathUtil::InverseMapQuadToLocalSpace(transform, clip\_quad); |
|  |  |
|  | rpdq\_params.filter\_bounds.Intersect( |
|  | gfx::ToEnclosingRect(local\_clip.BoundingBox())); |
|  | // If we've been fully clipped out (by crop rect or clipping), there's |
|  | // nothing to draw. |
|  | if(rpdq\_params.filter\_bounds.IsEmpty()){ |
|  | return rpdq\_params; |
|  | } |
|  |  |
|  | rpdq\_params.image\_filter = sk\_filter->makeWithLocalMatrix(local\_matrix); |
|  |  |
|  | // Attempt to simplify the image filter to a color filter, which enables |
|  | // the RPDQ effects to be applied more efficiently. |
|  | SkColorFilter\* color\_filter\_ptr =nullptr; |
|  | if(rpdq\_params.image\_filter){ |
|  | if(rpdq\_params.image\_filter->asAColorFilter(&color\_filter\_ptr)){ |
|  | // asAColorFilter already ref'ed the filter when true is returned, |
|  | // reset() does not add a ref itself, so everything is okay. |
|  | rpdq\_params.color\_filter.reset(color\_filter\_ptr); |
|  | } |
|  | } |
|  | } |
|  | } |
|  |  |
|  | // Convert CC image filters for the backdrop into a SkImageFilter root node |
|  | if(backdrop\_filters){ |
|  | DCHECK(!backdrop\_filters->IsEmpty()); |
|  |  |
|  | // Must account for clipping that occurs for backdrop filters, since their |
|  | // input content has already been clipped to the output rect. |
|  | gfx::Rect deviceRect = gfx::ToEnclosingRect(cc::MathUtil::MapClippedRect( |
|  | params->content\_device\_transform, gfx::RectF(quad->rect))); |
|  | gfx::Rect outRect =MoveFromDrawToWindowSpace( |
|  | current\_frame()->current\_render\_pass->output\_rect); |
|  | outRect.Intersect(deviceRect); |
|  | gfx::Vector2dF offset =(deviceRect.top\_right()- outRect.top\_right())+ |
|  | (deviceRect.bottom\_left()- outRect.bottom\_left()); |
|  |  |
|  | auto bg\_paint\_filter = cc::RenderSurfaceFilters::BuildImageFilter( |
|  | \*backdrop\_filters, gfx::SizeF(outRect.size()), offset); |
|  | auto sk\_bg\_filter = |
|  | bg\_paint\_filter ? bg\_paint\_filter->cached\_sk\_filter\_ :nullptr; |
|  |  |
|  | if(sk\_bg\_filter){ |
|  | rpdq\_params.backdrop\_filter = |
|  | sk\_bg\_filter->makeWithLocalMatrix(local\_matrix); |
|  | } |
|  | } |
|  |  |
|  | // Determine if the backdrop filter has its own clip (which only needs to be |
|  | // checked when we have a backdrop filter to apply) |
|  | if(rpdq\_params.backdrop\_filter){ |
|  | const base::Optional<gfx::RRectF> backdrop\_filter\_bounds = |
|  | BackdropFilterBoundsForPass(quad->render\_pass\_id); |
|  | if(backdrop\_filter\_bounds){ |
|  | // The backdrop filters effect will be cropped by these bounds. If the |
|  | // bounds are empty, discard the backdrop filter now since none of it |
|  | // would have been visible anyways. |
|  | if(backdrop\_filter\_bounds->IsEmpty()){ |
|  | rpdq\_params.backdrop\_filter =nullptr; |
|  | }else{ |
|  | rpdq\_params.backdrop\_filter\_bounds =\*backdrop\_filter\_bounds; |
|  | // Scale by the filter's scale, but don't apply filter origin |
|  | rpdq\_params.backdrop\_filter\_bounds->Scale(quad->filters\_scale.x(), |
|  | quad->filters\_scale.y()); |
|  |  |
|  | // If there are also regular image filters, they apply to the area of |
|  | // the backdrop\_filter\_bounds too, so expand the backdrop bounds and |
|  | // join it with the main filter bounds. |
|  | if(rpdq\_params.image\_filter){ |
|  | gfx::Rect backdrop\_rect = |
|  | gfx::ToEnclosingRect(rpdq\_params.backdrop\_filter\_bounds->rect()); |
|  | rpdq\_params.filter\_bounds.Union( |
|  | filters->MapRect(backdrop\_rect, local\_matrix)); |
|  | } |
|  | } |
|  | } |
|  | } |
|  |  |
|  | return rpdq\_params; |
|  | } |
|  |  |
|  | voidSkiaRenderer::DrawRenderPassQuad(constRenderPassDrawQuad\* quad, |
|  | DrawQuadParams\* params){ |
|  | DrawRPDQParams rpdq\_params =CalculateRPDQParams(quad, params); |
|  | if(rpdq\_params.filter\_bounds.IsEmpty()) |
|  | return; |
|  |  |
|  | auto bypass = render\_pass\_bypass\_quads\_.find(quad->render\_pass\_id); |
|  | // When Render Pass has a single quad inside we would draw that directly. |
|  | if(bypass != render\_pass\_bypass\_quads\_.end()){ |
|  | BypassMode mode = |
|  | CalculateBypassParams(bypass->second,&rpdq\_params, params); |
|  | if(mode ==BypassMode::kDrawTransparentQuad){ |
|  | DrawColoredQuad(SK\_ColorTRANSPARENT,&rpdq\_params, params); |
|  | }elseif(mode ==BypassMode::kDrawBypassQuad){ |
|  | DrawQuadInternal(bypass->second,&rpdq\_params, params); |
|  | }// else mode == kSkip |
|  | return; |
|  | } |
|  |  |
|  | // A real render pass that was turned into an image |
|  | auto iter = render\_pass\_backings\_.find(quad->render\_pass\_id); |
|  | DCHECK(render\_pass\_backings\_.end()!= iter); |
|  | // This function is called after AllocateRenderPassResourceIfNeeded, so |
|  | // there should be backing ready. |
|  | RenderPassBacking& backing = iter->second; |
|  |  |
|  | sk\_sp<SkImage> content\_image; |
|  | switch(draw\_mode\_){ |
|  | caseDrawMode::DDL:{ |
|  | content\_image = skia\_output\_surface\_->MakePromiseSkImageFromRenderPass( |
|  | quad->render\_pass\_id, backing.size, backing.format, |
|  | backing.generate\_mipmap, backing.color\_space.ToSkColorSpace()); |
|  | break; |
|  | } |
|  | caseDrawMode::SKPRECORD:{ |
|  | content\_image =SkImage::MakeFromPicture( |
|  | backing.picture, |
|  | SkISize::Make(backing.size.width(), backing.size.height()),nullptr, |
|  | nullptr,SkImage::BitDepth::kU8, |
|  | backing.color\_space.ToSkColorSpace()); |
|  | return; |
|  | } |
|  | } |
|  |  |
|  | // If the RP generated mipmaps when it was created, set quality to medium, |
|  | // which turns on mipmap filtering in Skia. |
|  | if(backing.generate\_mipmap) |
|  | params->filter\_quality = kMedium\_SkFilterQuality; |
|  |  |
|  | params->vis\_tex\_coords = cc::MathUtil::ScaleRectProportional( |
|  | quad->tex\_coord\_rect, gfx::RectF(quad->rect), params->visible\_rect); |
|  | gfx::RectF valid\_texel\_bounds(content\_image->width(), |
|  | content\_image->height()); |
|  |  |
|  | // When the RPDQ was needed because of a copy request, it may not require any |
|  | // advanced filtering/effects at which point it's basically a tiled quad. |
|  | if(!rpdq\_params.image\_filter &&!rpdq\_params.backdrop\_filter && |
|  | !rpdq\_params.mask\_image){ |
|  | DCHECK(!MustFlushBatchedQuads(quad,nullptr,\*params)); |
|  | AddQuadToBatch(content\_image.get(), valid\_texel\_bounds, params); |
|  | return; |
|  | } |
|  |  |
|  | // The paint is complex enough that it has to be drawn on its own, and since |
|  | // MustFlushBatchedQuads() was optimistic, we manage the flush here. |
|  | if(!batched\_quads\_.empty()) |
|  | FlushBatchedQuads(); |
|  |  |
|  | SkPaint paint = params->paint(); |
|  | DrawSingleImage(content\_image.get(), valid\_texel\_bounds,&rpdq\_params,&paint, |
|  | params); |
|  | } |
|  |  |
|  | voidSkiaRenderer::CopyDrawnRenderPass( |
|  | const copy\_output::RenderPassGeometry& geometry, |
|  | std::unique\_ptr<CopyOutputRequest> request){ |
|  | // TODO(weiliangc): Make copy request work. (crbug.com/644851) |
|  | TRACE\_EVENT0("viz","SkiaRenderer::CopyDrawnRenderPass"); |
|  |  |
|  | switch(draw\_mode\_){ |
|  | caseDrawMode::DDL:{ |
|  | // Root framebuffer uses id 0 in SkiaOutputSurface. |
|  | RenderPassId render\_pass\_id =0; |
|  | constauto\*const render\_pass = current\_frame()->current\_render\_pass; |
|  | if(render\_pass != current\_frame()->root\_render\_pass){ |
|  | render\_pass\_id = render\_pass->id; |
|  | } |
|  | skia\_output\_surface\_->CopyOutput(render\_pass\_id, geometry, |
|  | render\_pass->color\_space, |
|  | std::move(request)); |
|  | break; |
|  | } |
|  | caseDrawMode::SKPRECORD:{ |
|  | NOTIMPLEMENTED(); |
|  | break; |
|  | } |
|  | } |
|  | } |
|  |  |
|  | #if defined(OS\_WIN) |
|  | voidSkiaRenderer::SetEnableDCLayers(bool enable){ |
|  | skia\_output\_surface\_->SetEnableDCLayers(enable); |
|  | } |
|  | #endif |
|  |  |
|  | voidSkiaRenderer::DidChangeVisibility(){ |
|  | if(visible\_) |
|  | output\_surface\_->EnsureBackbuffer(); |
|  | else |
|  | output\_surface\_->DiscardBackbuffer(); |
|  | } |
|  |  |
|  | voidSkiaRenderer::FinishDrawingQuadList(){ |
|  | if(!batched\_quads\_.empty()) |
|  | FlushBatchedQuads(); |
|  | switch(draw\_mode\_){ |
|  | caseDrawMode::DDL:{ |
|  | base::OnceClosure on\_finished\_callback; |
|  |  |
|  | // Signal \|current\_frame\_resource\_fence\_\| when the root render pass is |
|  | // finished. |
|  | if(current\_frame\_resource\_fence\_ && |
|  | current\_frame\_resource\_fence\_->WasSet()&& |
|  | current\_frame()->current\_render\_pass == |
|  | current\_frame()->root\_render\_pass){ |
|  | on\_finished\_callback = |
|  | base::BindOnce(&FrameResourceFence::Signal, |
|  | std::move(current\_frame\_resource\_fence\_)); |
|  | } |
|  | gpu::SyncToken sync\_token = |
|  | skia\_output\_surface\_->SubmitPaint(std::move(on\_finished\_callback)); |
|  |  |
|  | lock\_set\_for\_external\_use\_->UnlockResources(sync\_token); |
|  | break; |
|  | } |
|  | caseDrawMode::SKPRECORD:{ |
|  | current\_canvas\_->flush(); |
|  | sk\_sp<SkPicture> picture = current\_recorder\_->finishRecordingAsPicture(); |
|  | \*current\_picture\_ = picture; |
|  | } |
|  | } |
|  | } |
|  |  |
|  | voidSkiaRenderer::GenerateMipmap(){ |
|  | // This is a no-op since setting FilterQuality to high during drawing of |
|  | // RenderPassDrawQuad is what actually generates generate\_mipmap. |
|  | } |
|  |  |
|  | GrContext\*SkiaRenderer::GetGrContext(){ |
|  | switch(draw\_mode\_){ |
|  | caseDrawMode::DDL: |
|  | returnnullptr; |
|  | caseDrawMode::SKPRECORD: |
|  | returnnullptr; |
|  | } |
|  | } |
|  |  |
|  | voidSkiaRenderer::UpdateRenderPassTextures( |
|  | constRenderPassList& render\_passes\_in\_draw\_order, |
|  | const base::flat\_map<RenderPassId,RenderPassRequirements>& |
|  | render\_passes\_in\_frame){ |
|  | std::vector<RenderPassId> passes\_to\_delete; |
|  | for(constauto& pair : render\_pass\_backings\_){ |
|  | auto render\_pass\_it = render\_passes\_in\_frame.find(pair.first); |
|  | if(render\_pass\_it == render\_passes\_in\_frame.end()){ |
|  | passes\_to\_delete.push\_back(pair.first); |
|  | continue; |
|  | } |
|  |  |
|  | constRenderPassRequirements& requirements = render\_pass\_it->second; |
|  | constRenderPassBacking& backing = pair.second; |
|  | bool size\_appropriate = backing.size.width()>= requirements.size.width()&& |
|  | backing.size.height()>= requirements.size.height(); |
|  | bool mipmap\_appropriate = |
|  | !requirements.generate\_mipmap \|\| backing.generate\_mipmap; |
|  | if(!size\_appropriate \|\|!mipmap\_appropriate) |
|  | passes\_to\_delete.push\_back(pair.first); |
|  | } |
|  |  |
|  | // Delete RenderPass backings from the previous frame that will not be used |
|  | // again. |
|  | for(size\_t i =0; i < passes\_to\_delete.size();++i){ |
|  | auto it = render\_pass\_backings\_.find(passes\_to\_delete\[i\]); |
|  | render\_pass\_backings\_.erase(it); |
|  | } |
|  |  |
|  | if(is\_using\_ddl()&&!passes\_to\_delete.empty()){ |
|  | skia\_output\_surface\_->RemoveRenderPassResource(std::move(passes\_to\_delete)); |
|  | } |
|  | } |
|  |  |
|  | voidSkiaRenderer::AllocateRenderPassResourceIfNeeded( |
|  | constRenderPassId& render\_pass\_id, |
|  | constRenderPassRequirements& requirements){ |
|  | auto it = render\_pass\_backings\_.find(render\_pass\_id); |
|  | if(it != render\_pass\_backings\_.end()) |
|  | return; |
|  |  |
|  | // TODO(penghuang): check supported format correctly. |
|  | gpu::Capabilities caps; |
|  | caps.texture\_format\_bgra8888 =true; |
|  | GrContext\* gr\_context =GetGrContext(); |
|  | switch(draw\_mode\_){ |
|  | caseDrawMode::DDL: |
|  | break; |
|  | caseDrawMode::SKPRECORD:{ |
|  | render\_pass\_backings\_.emplace( |
|  | render\_pass\_id, |
|  | RenderPassBacking(requirements.size, requirements.generate\_mipmap, |
|  | current\_frame()->current\_render\_pass->color\_space)); |
|  | return; |
|  | } |
|  | } |
|  | render\_pass\_backings\_.emplace( |
|  | render\_pass\_id, |
|  | RenderPassBacking(gr\_context, caps, requirements.size, |
|  | requirements.generate\_mipmap, |
|  | current\_frame()->current\_render\_pass->color\_space)); |
|  | } |
|  |  |
|  | SkiaRenderer::RenderPassBacking::RenderPassBacking( |
|  | GrContext\* gr\_context, |
|  | const gpu::Capabilities& caps, |
|  | const gfx::Size& size, |
|  | bool generate\_mipmap, |
|  | const gfx::ColorSpace& color\_space) |
|  | : size(size), generate\_mipmap(generate\_mipmap), color\_space(color\_space){ |
|  | if(color\_space.IsHDR()){ |
|  | // If a platform does not support half-float renderbuffers then it should |
|  | // not should request HDR rendering. |
|  | // DCHECK(caps.texture\_half\_float\_linear); |
|  | // DCHECK(caps.color\_buffer\_half\_float\_rgba); |
|  | format = RGBA\_F16; |
|  | }else{ |
|  | format =PlatformColor::BestSupportedTextureFormat(caps); |
|  | } |
|  |  |
|  | // For DDL, we don't need create teh render\_pass\_surface here, and we will |
|  | // create the SkSurface by SkiaOutputSurface on Gpu thread. |
|  | if(!gr\_context) |
|  | return; |
|  |  |
|  | constexpruint32\_t flags =0; |
|  | // LegacyFontHost will get LCD text and skia figures out what type to use. |
|  | SkSurfaceProps surface\_props(flags,SkSurfaceProps::kLegacyFontHost\_InitType); |
|  | int msaa\_sample\_count =0; |
|  | SkColorType color\_type = |
|  | ResourceFormatToClosestSkColorType(true/\\* gpu\_compositing\*/, format); |
|  | SkImageInfo image\_info = |
|  | SkImageInfo::Make(size.width(), size.height(), color\_type, |
|  | kPremul\_SkAlphaType, color\_space.ToSkColorSpace()); |
|  | render\_pass\_surface =SkSurface::MakeRenderTarget( |
|  | gr\_context,SkBudgeted::kNo, image\_info, msaa\_sample\_count, |
|  | kTopLeft\_GrSurfaceOrigin,&surface\_props, generate\_mipmap); |
|  | } |
|  |  |
|  | SkiaRenderer::RenderPassBacking::RenderPassBacking( |
|  | const gfx::Size& size, |
|  | bool generate\_mipmap, |
|  | const gfx::ColorSpace& color\_space) |
|  | : size(size), generate\_mipmap(generate\_mipmap), color\_space(color\_space){ |
|  | recorder = std::make\_unique<SkPictureRecorder>(); |
|  | } |
|  |  |
|  | SkiaRenderer::RenderPassBacking::~RenderPassBacking(){} |
|  |  |
|  | SkiaRenderer::RenderPassBacking::RenderPassBacking( |
|  | SkiaRenderer::RenderPassBacking&& other) |
|  | : size(other.size), |
|  | generate\_mipmap(other.generate\_mipmap), |
|  | color\_space(other.color\_space), |
|  | format(other.format){ |
|  | render\_pass\_surface = other.render\_pass\_surface; |
|  | other.render\_pass\_surface =nullptr; |
|  | recorder = std::move(other.recorder); |
|  | } |
|  |  |
|  | SkiaRenderer::RenderPassBacking&SkiaRenderer::RenderPassBacking::operator=( |
|  | SkiaRenderer::RenderPassBacking&& other){ |
|  | size = other.size; |
|  | generate\_mipmap = other.generate\_mipmap; |
|  | color\_space = other.color\_space; |
|  | format = other.format; |
|  | render\_pass\_surface = other.render\_pass\_surface; |
|  | other.render\_pass\_surface =nullptr; |
|  | recorder = std::move(other.recorder); |
|  | return\*this; |
|  | } |
|  |  |
|  | boolSkiaRenderer::IsRenderPassResourceAllocated( |
|  | constRenderPassId& render\_pass\_id)const{ |
|  | auto it = render\_pass\_backings\_.find(render\_pass\_id); |
|  | return it != render\_pass\_backings\_.end(); |
|  | } |
|  |  |
|  | gfx::SizeSkiaRenderer::GetRenderPassBackingPixelSize( |
|  | constRenderPassId& render\_pass\_id){ |
|  | auto it = render\_pass\_backings\_.find(render\_pass\_id); |
|  | DCHECK(it != render\_pass\_backings\_.end()); |
|  | return it->second.size; |
|  | } |
|  |  |
|  | }// namespace viz |