# Simple Scene Descriptor Version 1.0 Specification
**Work in Progress**

**S**imple **S**cene **D**escriptor (**SSD**) is a file format to describe transformations on models to create a 3D scene. SSD is **NOT** a mesh transport format, it does **not** carry mesh data. It **only** carries transformations and tints.
It is usable in a JSON and binary format. The goal of SSD is to be easy and straightforward to implement (in both directions, import and export). 

## 1. Samples
### 1a. JSON (.ssd)
```json
{
  "version": 1,
  "meshidType": 0,
  "modelCount": 3,
  "models": [
    "house",
    "campfire",
    "tree"
  ],
  "objectCount": 3,
  "scene": [
    {
      "model": 0,
      "transformation": {
        "position": [0.0, 0.0, 0.0],
        "rotation": [0.0, 0.0, 0.0, 1.0],
        "scale": [1.0, 1.0, 1.0]
      },
      "tint": [1.0, 1.0, 1.0, 1.0]
    },
    {
      "model": 1,
      "transformation": {
        "position": [-1.0, 0.0, 0.0],
        "rotation": [0.0, 0.7071067811865476, 0.0, 0.7071067811865476],
        "scale": [1.0, 1.0, 1.0]
      },
      "tint": [1.0, 1.0, 1.0, 1.0]
    },
    {
      "model": 2,
      "transformation": {
        "position": [-0.5, 0.0, 1.0],
        "rotation": [0.0, 0.0, 0.0, 1.0],
        "scale": [0.75, 0.75, 0.75]
      },
      "tint": [0.0, 0.0, 0.5, 1.0]
    }
  ]
}
```

## 1b. Binary (.ssdb)
```
(begin metadata section)
0x66D0 (magic number)
0x01 (version identifier)
0x00 (meshid type)
0x0003 (model count)
0x00000003 (object count)
... (model section size)
... (total data section size)

(begin data section)
(model section)
(bytes | utf-8 string)
0x00000005 house
0x00000008 campfire
0x00000004 tree

(scene section)
0x0000 (model reference)
0x0000000000000000 (transformation x)
0x0000000000000000 (transformation y)
0x0000000000000000 (transformation z)
0x0000000000000000 (rotation x)
0x0000000000000000 (rotation y)
0x0000000000000000 (rotation z)
0x3FF0000000000000 (rotation w)
0x3FF0000000000000 (scale x)
0x3FF0000000000000 (scale y)
0x3FF0000000000000 (scale z)
0x3FF0000000000000 (tint r)
0x3FF0000000000000 (tint g)
0x3FF0000000000000 (tint b)
0x3FF0000000000000 (tint a)

(other scene objects left out)
```

## 2. General Specification
The following applies to all subspecifications of SSD. The terms **"importer"**, **"exporter"**, **"application"**, **"user"**, and **"throw"** are regularly used. These are the respective definitions

| Term | Definition |
|------|------------|
| Importer | An implementation that parses SSD files and returns the deserialized scene |
| Exporter | An implementation that creates SSD files and returns a serialized scene |
| Application | A program of any kind that uses a SSD importer |
| User | The user of an importer, exporter, or application |
| Throw | Returning an error in any fashion, not specifically throwing an exception |

### 2a. Import Errors
SSD importers should be designed to not crash on an error. Instead the importer should gracefully fail, return an error code, and allow the application to decide how to continue. Error codes should be represented as an 8-bit unsigned integer,
and its value should be as such

| Value | Name | JSON? | Binary? | Implementation Specific? | Description |
|-------|------|-------|---------|--------------------------|-------------|
| `1`   | Generic fatal error | &check; | &check; | &cross; | Something wrong happened not related with the scene. IE: memory allocation failed |
| `2`   | File not found | &check; | &check; | &cross; | Could not find the file |
| `3`   | Fatal file error | &check; | &check; | &cross; | Something wrong happened when trying to read the file |
| `4`   | Unsupported byte order (Big Endian) | &cross; | &check; | &cross; | The SSD file is a big endian SSD file, but the importer does not support such ordering |
| `5`   | Unsupported byte order (Little Endian) | &cross; | &check; | &cross; | The SSD file is a little endian SSD file, but the importer does not support such ordering |
| `6`   | Unsupported version | &check; | &check; | &cross; | The version specified in the SSD file is unsupported |
| `7`   | Invalid meshid type | &check; | &check; | &cross; | The meshid type is greater than 2 |
| `8`   | No asset directory supplied | &check; | &check; | &cross; | The SSD file uses meshid type 1, however the application did not supply an asset directory |
| `9`   | No models | &check; | &check; | &cross; | A non-empty scene is supplied, but there are no models |
| `10`  | Inaccurate model count | &check; | &check; | &check; | The model count field and the actual model count do not match |
| `11`  | Inaccurate object count | &check; | &check; | &check; | The object count field and the actual object count do not match |
| `12`  | Inaccurate model section size | &cross; | &check; | &check; | The model section size field and the actual model section size do not match |
| `13`  | Inaccurate total data section size | &cross; | &check; | &check; | The total data section size field and the actual data section size field do not match |
| `14`  | Inaccurate meshid string bytes field | &cross; | &check; | &check; | The meshid string bytes field and the actual amount of meshid string bytes do not match |
| `15`  | JSON Parsing Error | &check; | &cross; | &cross; | The file is not JSON-compliant |
| `16`  | Negative tint value | &check; | &check; | &cross; | An object's tint has a component that is negative |
| `17`  | Invalid tint value | &check; | &check; | &cross; | An object's tint has a component that is greater than 1.0 |
| `18`  | Invalid rotation value | &check; | &check; | &cross; | An object's rotation has a component not within the inclusive range \[-1.0, 1.0\] |
| `19`  | Non-unit rotation value | &check; | &check; | &cross; | An object's rotation is not a normalized quaternion |
| `20`  | Negative model index | &check; | &cross; | &cross; | The model index is negative |
| `21`  | Invalid model index | &check; | &check; | &cross; | The model index is greater than or equal to the model count |
| `22`  | Degenerate file | &check; | &check; | &check; | The file is missing a field, it is corrupted, or it is degenerate in another way |
| `23`  | Wrong type for field | &check; | &cross; | &cross; | The field does not meet the exact type requirements. IE: a negative value is passed in a non-negative field. Use this only when a more specific error does not exist |
| `24`  | Invalid floating-point value | &check; | &check; | &cross; | A floating-point field had `NaN` or infinity |
| `25`  | Duplicate JSON fields | &check; | &cross; | &check; | Multiple fields with the same name exist |

While not necessarily recommended or discouraged, if an error code matches an existing error type in the implementation language, such as a `FileNotFound` exception, the implementation is allowed to use those error types instead.
However, if the importer logs or is user-facing in any way, it should still display the SSD error code.

It is encouraged to have descriptions to explain exactly what happened if possible, especially if the importer logs or is user-facing, however it is not required.

All implementations are expected to handle all of the specified failures, gracefully fail, and return the appropriate error code. For example, an implementation may not skip checking the version type or meshid type.
An implementation may also not correct the failure instead of returning an error. For example, clamping the meshid type to a valid range. 

There are **exceptions** to both rules:
 - Implementations may skip handling/checking for failures associated with "implementation specific" errors. Exporters and users **must not** rely on the implementation gracefully failing on these failures. For example,
an implementation does **not** have to verify the model count field and the actual model count match.
 - Implementations **must** skip handling/checking for failures associated with errors that are not relevant to the file type. For example, JSON SSD importers should not check byteordering.
 - Implementations may attempt to correct "Fatal file errors" and "Non-unit rotation value" errors (normalize the quaternion).

Implementations of the JSON subspecification **must not** throw the "degenerate file" error for unknown JSON fields, and implementations of the binary subspecification are **heavily discouraged** from throwing the "degenerate file" error
when there is extra data appended to the end of the file.

**Footnote:**

"Degenerate file" error is implementation-specific (and thus optional to implement) because some implementations may take advantage of knowing the exact format of an SSD file to copy large chunks of data at once.
However, it is **heavily** recommended to handle degenerate files when possible and to allow extra data appended to the end of the file.

"Duplicate fields" error is implementation-specific because the JSON specification does not require a certain behavior for duplicate fields. If the JSON parser gives some way to detect duplicate fields, it is **heavily encouraged** to
implement the error. 

Implementations of the JSON subspecification are **heavily encouraged** to implement errors 10 and 11 (inaccurate model count/object count) as they are typically trivial to do. However, it is reasonable not to implement it if the implementation
ignores the model/object count fields and simply uses the JSON parser to get the length. If the JSON parser does not provide the length, it is also reasonable not to implement the errors.

### 2b. Export Errors
This specification is written envisioning exporters mainly being built as plugins/tools used within 3D editors. As such, error codes are less relevant as the input data is constructed by the plugin/tool.
Thus, no specific error codes are specified for exporters. However, in line with good design practices, it is recommended to design exporters such as to not crash on an error.

### 2c. Versions
It is not necessary for implementations to support all versions to be compliant with a certain version. However, it is encouraged for generic libraries to support as many relevant versions as possible.

The version field **must** be a positive integer and at least 8-bits (stricter size restrictions may be placed in subspecifications, but no less than 8-bits).

### 2d. Meshes and Mesh IDs
Meshes represent the backing data for models and are not included in the SSD file. Instead they are referred to by mesh IDs. Mesh IDs **must** be UTF-8 strings and come in three types

| Value | Type | Description | Example |
|-------|------|-------------|---------|
| `0`  | Named Identifiers | Refer to a mesh by a name, then the application resolves the dependency | `tree` |
| `1`  | Asset-relative path | A path to a mesh, relative to an asset directory specified by the application | `models/tree.obj` |
| `2`  | Scene-relative path | A path to a mesh, relative to the location of the SSD file | `../models/tree.obj` |

It is recommended to use named identifiers (type 0) as it is the most flexible option and best matches the use-case for SSD. Type 1 and 2 paths exist for flexibility but are not recommended, and are thus not required to be implemented.
However, importers and exporters generally should support all three types.

Should a scene use type 2 mesh IDs, importers should resolve the path and return either a complete absolute path, **or** a path relative to the application's working directory.
Should a scene use type 1 mesh IDs, the importer should not resolve the path. Instead, prepend the application-supplied asset directory to the path and return the result. Asset directories are expected to already be either absolute paths
or relative to the application's working directory. If the application does not supply an asset directory, the importer may throw the "No asset directory supplied" error (see 2a). It is also sufficient to enforce the existence of an asset directory via the type system if possible.

Exporters **must** never export a mesh ID as an absolute path, and **must** normalize paths to use forward-slashes instead of backslashes

Under no circumstance should an importer load the meshes. SSD is strictly a descriptor format, not a mesh data transport format.

The mesh ID type field **must** be a non-negative integer and at least 8-bits (stricter size restrictions may be placed in subspecifications, but no less than 8-bits).

**Footnote:**

There should be security concerns about path (type 1 and 2) mesh IDs, applications should be careful when loading the file at the resolved path, and importers are **heavily encouraged** to return either a copy of the original unresolved path
or (preferably) a boolean denoting if the parent-directory operator was used (`../`). Furthermore, applications must always be careful when loading the file even when parent-directory operators aren't used, as they can resolve to symlinks.

### 2e. Models
As previously discussed (see 2d), models are the primitives that refer to the underlying mesh data. A model is just a reference to a mesh, done with a mesh ID (see 2d). Models are stored in a list/table/array and are then accessed by an index.
For example, model index 0 may point to a model with mesh ID "tree". The underlying representation of a model in the file is simply just the mesh ID. See the following sample

| Index | Mesh ID (using type 0) |
|-------|------------------------|
| `0`   | `tree`                 |
| `1`   | `campfire`             |
| `2`   | `dog`                  |

Should we later want to reference the "dog" model, we can do that by using index 2.

A model count field should always come before the models field, the model count field should be a non-negative integer and at least 16-bits (stricter size restrictions may be placed in subspecifications, but no less than 16-bits).
The model count field may be zero (0), or in other words there may be no models in a scene. However, if there are no models, the scene must be empty (no objects). Otherwise, the "No Models" error must be thrown (see 2a).

### 2f. Scenes and Objects
SSDs may **only** contain **one** (1) scene. Should a user want to combine all scenes into one file, there already exists many solutions, and it is even trivial to do from scratch. Scenes are composed of "objects".
There may be no objects in a scene, but if there are objects in a scene, there **must** be at least one (1) model (see 2e).


Objects are made up of the following fields

| Name | Type | Size/Precision (bits) | Description |
|------|------|--------------|-------------|
| Model Index | Non-negative integer | The same size as the model count field (see 2e) | An index corresponding to the object's model (see 2e) |
| Transformation / Position X | Floating | 64-bit | X-component of the position component of the transformation | 
| Transformation / Position Y | Floating | 64-bit | Y-component of the position component of the transformation |
| Transformation / Position Z | Floating | 64-bit | Z-component of the position component of the transformation |
| Transformation / Rotation X | Floating | 64-bit | X-component of the rotation component of the transformation, must be within the inclusive range \[-1.0, 1.0\]  |
| Transformation / Rotation Y | Floating | 64-bit | Y-component of the rotation component of the transformation, must be within the inclusive range \[-1.0, 1.0\]  |
| Transformation / Rotation Z | Floating | 64-bit | Z-component of the rotation component of the transformation, must be within the inclusive range \[-1.0, 1.0\]  |
| Transformation / Rotation W | Floating | 64-bit | W-component of the rotation component of the transformation, must be within the inclusive range \[-1.0, 1.0\]  |
| Transformation / Scale X | Floating | 64-bit | X-component of the scale component of the transformation |
| Transformation / Scale Y | Floating | 64-bit | Y-component of the scale component of the transformation |
| Transformation / Scale Z | Floating | 64-bit | Z-component of the scale component of the transformation |
| Tint R | Floating | 64-bit | Red channel of the object's tint, must be within the inclusive range \[0.0, 1.0\] |
| Tint G | Floating | 64-bit | Green channel of the object's tint, must be within the inclusive range \[0.0, 1.0\] |
| Tint B | Floating | 64-bit | Blue channel of the object's tint, must be within the inclusive range \[0.0, 1.0\] |
| Tint A | Floating | 64-bit | Alpha channel of the object's tint, must be within the inclusive range \[0.0, 1.0\] |

Importers **must** verify that the rotation component is a (sufficiently) normalized quaternion. A quaternion is considered sufficiently normalized if the condition `abs((x^2 + y^2 + z^2 + w^2) - 1.0) <= 10^(-6)` is met. If the rotation component is non-unit (not normalized), throw the "Non-unit rotation" error or normalize (see 2a).
The reason importers should use a tolerance to check the rotation component's normalization is because of floating-point rounding/imprecision.

If an individual component (X,Y,Z,W) of the rotation component is outside of the range \[-1.0, 1.0\], importers **must** throw the "Invalid rotation value" error (see 2a).

If an individual component (R,G,B,A) of an object's tint is outside of the range \[0.0, 1.0\], importers **must** throw the "Invalid tint value" error (see 2a).

Implementations **must** allow individual components (X,Y,Z) of the scale component to be zero (0). The **application** must then handle degenerate transformations.
Implementations **must** also allow individual components (X,Y,Z) of the scale component to be negative.

All floating-point fields **must not** be set to `NaN` or infinity. Importers **must** throw the "Invalid floating-point value" error (see 2a) if such values appear.

It is recommended and encouraged that exporters also do the same checks (especially with debug-build assertions), however it is not required.

In some subspecifications, such as JSON, it is not possible to set a certain precision or signedness to a value. **Importers must** then verify the values are valid (and exporters are encouraged, but not required, to do the same).
If the values are invalid, throw the appropriate value (see 2a) or the "Wrong type for field" error (see 2a).

All floating-point values must be IEEE 754 binary64 values, and **exporters must** serialize floating-point values with sufficient decimal precision to guarantee lossless round-tripping of IEEE 754 binary64 values.

### 2g. Objects continued
The coordinate system in SSD is a right-handed Cartesian system with positive Y pointing up, positive X pointing right, and positive Z defined by the cross product of +X and +Y.
Rotations in SSD are represented by normalized quaternions (ordered `XYZW`), using the active rotation convention from an object's local coordinate system into the scene coordinate system.
Lastly, the RGBA color space in SSD is sRGB-encoded with the alpha channel being linear.

Exporters **must** convert their source data to match SSD's coordinate system, quaternion ordering, and color space if necessary. Importers **must never** convert the data in SSD
to another coordinate system, quaternion ordering, or color space. If an application requires this, the application can postprocess the deserialized scene itself to convert the data.

