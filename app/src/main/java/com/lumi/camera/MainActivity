package com.lumi.camera

import android.Manifest
import android.content.ContentValues
import android.content.pm.PackageManager
import android.graphics.Bitmap
import android.graphics.BitmapFactory
import android.graphics.Color
import android.os.Bundle
import android.provider.MediaStore
import android.util.Size
import android.view.Gravity
import android.widget.*
import androidx.activity.ComponentActivity
import androidx.activity.result.contract.ActivityResultContracts
import androidx.camera.core.*
import androidx.camera.lifecycle.ProcessCameraProvider
import androidx.camera.view.PreviewView
import androidx.core.content.ContextCompat
import com.google.mlkit.vision.common.InputImage
import com.google.mlkit.vision.objects.ObjectDetection
import com.google.mlkit.vision.objects.defaults.ObjectDetectorOptions
import java.util.concurrent.Executors
import kotlin.math.roundToInt

class MainActivity : ComponentActivity() {
    private lateinit var preview: PreviewView
    private lateinit var advice: TextView
    private lateinit var stats: TextView
    private lateinit var zoomText: TextView
    private lateinit var exposureText: TextView
    private lateinit var zoom: SeekBar
    private lateinit var exposure: SeekBar
    private var imageCapture: ImageCapture? = null
    private var camera: Camera? = null
    private val executor = Executors.newSingleThreadExecutor()
    private var analysisBusy = false
    private val detector by lazy {
        val options = ObjectDetectorOptions.Builder()
            .setDetectorMode(ObjectDetectorOptions.STREAM_MODE)
            .enableMultipleObjects()
            .enableClassification()
            .build()
        ObjectDetection.getClient(options)
    }
    private val permission = registerForActivityResult(ActivityResultContracts.RequestPermission()) {
        if (it) startCamera() else advice.text = "Camera permission is needed to use LUMI."
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        buildUi()
        if (ContextCompat.checkSelfPermission(this, Manifest.permission.CAMERA) == PackageManager.PERMISSION_GRANTED) startCamera()
        else permission.launch(Manifest.permission.CAMERA)
    }

    private fun buildUi() {
        val bg = 0xFF10120F.toInt()
        val lime = 0xFFB8F36B.toInt()
        val layout = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL; setPadding(22, 24, 22, 18)
            setBackgroundColor(bg)
        }
        val brand = TextView(this).apply {
            text = "◉  L U M I"; textSize = 23f; setTextColor(lime); gravity = Gravity.CENTER_VERTICAL
        }
        layout.addView(brand, LinearLayout.LayoutParams(-1, 54))
        preview = PreviewView(this).apply {
            scaleType = PreviewView.ScaleType.FILL_CENTER
            implementationMode = PreviewView.ImplementationMode.COMPATIBLE
        }
        layout.addView(preview, LinearLayout.LayoutParams(-1, 0, 1f))
        stats = label("LIVE ANALYSIS  ·  Waiting for camera")
        layout.addView(stats)
        advice = label("LUMI is preparing your camera assistant.")
        layout.addView(advice)
        zoomText = label("ZOOM  ·  1.0×")
        layout.addView(zoomText)
        zoom = SeekBar(this).apply { max = 30; progress = 0 }
        layout.addView(zoom)
        exposureText = label("EXPOSURE  ·  0")
        layout.addView(exposureText)
        exposure = SeekBar(this).apply { max = 40; progress = 20 }
        layout.addView(exposure)
        val row = LinearLayout(this).apply { orientation = LinearLayout.HORIZONTAL; gravity = Gravity.CENTER }
        val capture = Button(this).apply {
            text = "●  TAKE PHOTO"; setTextColor(bg); setBackgroundColor(lime)
            setOnClickListener { takePhoto() }
        }
        val flip = Button(this).apply {
            text = "FLIP CAMERA"
            setOnClickListener { startCamera(CameraSelector.LENS_FACING_FRONT) }
        }
        row.addView(capture, LinearLayout.LayoutParams(0, 58, 1f))
        row.addView(flip, LinearLayout.LayoutParams(0, 58, 1f))
        layout.addView(row)
        setContentView(layout)

        zoom.setOnSeekBarChangeListener(object : SeekBar.OnSeekBarChangeListener {
            override fun onProgressChanged(s: SeekBar?, p: Int, user: Boolean) {
                val ratio = 1f + p / 10f
                zoomText.text = "ZOOM  ·  %.1f×".format(ratio)
                camera?.cameraControl?.setZoomRatio(ratio)
            }
            override fun onStartTrackingTouch(s: SeekBar?) {}
            override fun onStopTrackingTouch(s: SeekBar?) {}
        })
        exposure.setOnSeekBarChangeListener(object : SeekBar.OnSeekBarChangeListener {
            override fun onProgressChanged(s: SeekBar?, p: Int, user: Boolean) {
                val range = camera?.cameraInfo?.exposureState?.exposureCompensationRange
                if (range != null && range.lower <= range.upper) {
                    val index = (range.lower + (p / 40f * (range.upper - range.lower))).roundToInt()
                    exposureText.text = "EXPOSURE  ·  ${index} steps"
                    camera?.cameraControl?.setExposureCompensationIndex(index)
                } else exposureText.text = "EXPOSURE  ·  Auto"
            }
            override fun onStartTrackingTouch(s: SeekBar?) {}
            override fun onStopTrackingTouch(s: SeekBar?) {}
        })
    }

    private fun label(value: String) = TextView(this).apply {
        text = value; textSize = 13f; setTextColor(Color.WHITE)
        setPadding(4, 10, 4, 8)
    }

    private fun startCamera(lens: Int = CameraSelector.LENS_FACING_BACK) {
        val future = ProcessCameraProvider.getInstance(this)
        future.addListener({
            val provider = future.get()
            val selector = CameraSelector.Builder().requireLensFacing(lens).build()
            val previewUseCase = Preview.Builder().build().also { it.setSurfaceProvider(preview.surfaceProvider) }
            imageCapture = ImageCapture.Builder().setCaptureMode(ImageCapture.CAPTURE_MODE_MAXIMIZE_QUALITY).build()
            val analysis = ImageAnalysis.Builder()
                .setTargetResolution(Size(640, 480))
                .setBackpressureStrategy(ImageAnalysis.STRATEGY_KEEP_ONLY_LATEST).build()
            analysis.setAnalyzer(executor) { proxy -> analyze(proxy) }
            try {
                provider.unbindAll()
                camera = provider.bindToLifecycle(this, selector, previewUseCase, imageCapture, analysis)
                advice.text = "Camera ready · Point at a subject for live composition advice."
            } catch (e: Exception) { advice.text = "Unable to start camera: ${e.localizedMessage}" }
        }, ContextCompat.getMainExecutor(this))
    }

    private fun analyze(proxy: ImageProxy) {
        if (analysisBusy) { proxy.close(); return }
        val media = proxy.image
        if (media == null) { proxy.close(); return }
        analysisBusy = true
        val image = InputImage.fromMediaImage(media, proxy.imageInfo.rotationDegrees)
        detector.process(image)
            .addOnSuccessListener { objects ->
                runOnUiThread {
                    val first = objects.maxByOrNull { it.boundingBox.width() * it.boundingBox.height() }
                    if (first == null) {
                        advice.text = "No clear subject detected · Try moving closer or improving the light."
                    } else {
                        val box = first.boundingBox
                        val cx = box.centerX() / proxy.width.toFloat()
                        val cy = box.centerY() / proxy.height.toFloat()
                        val placement = when {
                            cx < .38f -> "Subject left · consider shifting framing right"
                            cx > .62f -> "Subject right · consider shifting framing left"
                            else -> "Subject centered · try a little breathing room"
                        }
                        val label = first.labels.maxByOrNull { it.confidence }?.text ?: "Subject"
                        advice.text = "$label detected · $placement"
                        stats.text = "LIVE AI  ·  ${objects.size} subject(s) · ${(first.labels.maxOfOrNull { it.confidence } ?: 0f).times(100).roundToInt()}% label confidence"
                    }
                }
            }
            .addOnFailureListener { runOnUiThread { advice.text = "AI analysis temporarily unavailable." } }
            .addOnCompleteListener { proxy.close(); analysisBusy = false }
    }

    private fun takePhoto() {
        val capture = imageCapture ?: return
        val values = ContentValues().apply {
            put(MediaStore.MediaColumns.DISPLAY_NAME, "LUMI_${System.currentTimeMillis()}.jpg")
            put(MediaStore.MediaColumns.MIME_TYPE, "image/jpeg")
            put(MediaStore.Images.Media.RELATIVE_PATH, "Pictures/LUMI")
        }
        val options = ImageCapture.OutputFileOptions.Builder(
            contentResolver, MediaStore.Images.Media.EXTERNAL_CONTENT_URI, values
        ).build()
        capture.takePicture(options, ContextCompat.getMainExecutor(this),
            object : ImageCapture.OnImageSavedCallback {
                override fun onImageSaved(result: ImageCapture.OutputFileResults) {
                    advice.text = "Photo saved to Pictures/LUMI · On-device capture complete."
                    Toast.makeText(this@MainActivity, "Saved to Pictures/LUMI", Toast.LENGTH_SHORT).show()
                }
                override fun onError(exception: ImageCaptureException) {
                    advice.text = "Capture failed: ${exception.localizedMessage}"
                }
            })
    }

    override fun onDestroy() {
        super.onDestroy()
        executor.shutdown()
        detector.close()
    }
}
