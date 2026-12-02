+++++++++++++++++++++++
pythoncapi_compat.h API
+++++++++++++++++++++++

The ``pythoncapi_compat.h`` header file provides implementations of around 150
recent functions for old Python versions.

Supported Python versions:

* Python 3.6 - 3.16
* PyPy 3.6 - 3.12

The limited C API is only supported on CPython.

A C11 subset (without optional features) is required, like ``static inline``
functions: see `PEP 7 <https://www.python.org/dev/peps/pep-0007/>`_.

C++03 and C++11 are supported on Python 3.6 and newer.

Private functions (name starting with ``_Py``) are not supported.

Latest version of the header file:
`pythoncapi_compat.h <https://raw.githubusercontent.com/python/pythoncapi-compat/main/pythoncapi_compat.h>`_.


Python 3.16
-----------

.. c:function:: PyObject* PyDict_AsFrozenDictAndClear(PyObject *dict)

   See `PyDict_AsFrozenDictAndClear() documentation <https://docs.python.org/dev/c-api/dict.html#c.PyDict_AsFrozenDictAndClear>`__.

.. c:function:: PyListBuilder* PyListBuilder_Create(Py_ssize_t size)

   See `PyListBuilder_Create() documentation <https://docs.python.org/dev/c-api/list.html#c.PyListBuilder_Create>`__.

.. c:function:: PyObject* PyListBuilder_Finish(PyListBuilder *builder)

   See `PyListBuilder_Finish() documentation <https://docs.python.org/dev/c-api/list.html#c.PyListBuilder_Finish>`__.

.. c:function:: void PyListBuilder_Discard(PyListBuilder *builder)

   See `PyListBuilder_Discard() documentation <https://docs.python.org/dev/c-api/list.html#c.PyListBuilder_Discard>`__.

.. c:function:: int PyListBuilder_Append(PyListBuilder *builder, PyObject *item)

   See `PyListBuilder_Append() documentation <https://docs.python.org/dev/c-api/list.html#c.PyListBuilder_Append>`__.

.. c:function:: int PyListBuilder_AppendSteal(PyListBuilder *builder, PyObject *item)

   See `PyListBuilder_AppendSteal() documentation <https://docs.python.org/dev/c-api/list.html#c.PyListBuilder_AppendSteal>`__.

.. c:function:: int PyListBuilder_Extend(PyListBuilder *builder, PyObject *iterable)

   See `PyListBuilder_Extend() documentation <https://docs.python.org/dev/c-api/list.html#c.PyListBuilder_Extend>`__.

.. c:function:: int PyListBuilder_ExtendArray(PyListBuilder *builder, PyObject *const *items, Py_ssize_t nitem)

   See `PyListBuilder_ExtendArray() documentation <https://docs.python.org/dev/c-api/list.html#c.PyListBuilder_ExtendArray>`__.

.. c:function:: int PyListBuilder_ExtendArraySteal(PyListBuilder *builder, PyObject *const *items, Py_ssize_t nitem)

   See `PyListBuilder_ExtendArraySteal() documentation <https://docs.python.org/dev/c-api/list.html#c.PyListBuilder_ExtendArraySteal>`__.


Python 3.15
-----------

.. c:function:: PyBytesWriter* PyBytesWriter_Create(Py_ssize_t size)
.. c:function:: void* PyBytesWriter_GetData(PyBytesWriter *writer)
.. c:function:: Py_ssize_t PyBytesWriter_GetSize(PyBytesWriter *writer)
.. c:function:: PyObject* PyBytesWriter_FinishWithSize(PyBytesWriter *writer, Py_ssize_t size)
.. c:function:: PyObject* PyBytesWriter_Finish(PyBytesWriter *writer)
.. c:function:: PyObject* PyBytesWriter_FinishWithPointer(PyBytesWriter *writer, void *buf)
.. c:function:: void PyBytesWriter_Discard(PyBytesWriter *writer)
.. c:function:: int PyBytesWriter_Resize(PyBytesWriter *writer, Py_ssize_t size)
.. c:function:: int PyBytesWriter_Grow(PyBytesWriter *writer, Py_ssize_t size)
.. c:function:: void* PyBytesWriter_GrowAndUpdatePointer(PyBytesWriter *writer, Py_ssize_t size, void *buf)
.. c:function:: int PyBytesWriter_WriteBytes(PyBytesWriter *writer, const void *bytes, Py_ssize_t size)
.. c:function:: int PyBytesWriter_Format(PyBytesWriter *writer, const char *format, ...)

   See `PyBytesWriter documentation  <https://docs.python.org/dev/c-api/bytes.html#pybyteswriter>`__.

   Not available on the limited C API.

.. c:function:: PyObject* PySys_GetAttr(const char *name)

   See `PySys_GetAttr() documentation  <https://docs.python.org/dev/c-api/sys.html#c.PySys_GetAttr>`__.

.. c:function:: PyObject* PySys_GetAttrString(const char *name)

   See `PySys_GetAttrString() documentation  <https://docs.python.org/dev/c-api/sys.html#c.PySys_GetAttrString>`__.

.. c:function:: PyObject* PySys_GetOptionalAttr(const char *name)

   See `PySys_GetOptionalAttr() documentation  <https://docs.python.org/dev/c-api/sys.html#c.PySys_GetOptionalAttr>`__.

.. c:function:: PyObject* PySys_GetOptionalAttrString(const char *name)

   See `PySys_GetOptionalAttrString() documentation  <https://docs.python.org/dev/c-api/sys.html#c.PySys_GetOptionalAttrString>`__.

.. c:function:: PyObject* PyTuple_FromArray(PyObject *const *array, Py_ssize_t size)

   See `PyTuple_FromArray() documentation  <https://docs.python.org/dev/c-api/tuple.html#c.PyTuple_FromArray>`__.

.. c:function:: Py_hash_t PyUnstable_Unicode_GET_CACHED_HASH(PyObject *op)

   See `PyUnstable_Unicode_GET_CACHED_HASH() documentation  <https://docs.python.org/dev/c-api/unicode.html#c.PyUnstable_Unicode_GET_CACHED_HASH>`__.

   On PyPy, always returns ``-1``.

   Not available on the limited C API.

.. c:function:: int PyUnstable_SetImmortal(PyObject *op)

   See `PyUnstable_SetImmortal() documentation  <https://docs.python.org/dev/c-api/object.html#c.PyUnstable_SetImmortal>`__.

   Availability: Python 3.13 and newer.

   Not available on PyPy, and not on the limited C API.

Not supported:

* ``PyABIInfo_Check()``
* ``PyAnyDict_Check()``
* ``PyAnyDict_CheckExact()``
* ``PyArg_ParseArray()``
* ``PyArg_ParseArrayAndKeywords()``
* ``PyFrozenDict_Check()``
* ``PyFrozenDict_CheckExact()``
* ``PyFrozenDict_New()``
* ``PyImport_CreateModuleFromInitfunc()``
* ``PyModule_FromSlotsAndSpec()``
* ``PyModule_GetState_DuringGC()``
* ``PyModule_GetToken_DuringGC()``
* ``PyObject_CallFinalizerFromDealloc()``
* ``PyObject_Dump()``
* ``PyObject_GetItemData_DuringGC()``
* ``PyObject_GetTypeData_DuringGC()``
* ``PyType_FromSlots()``
* ``PyType_GetBaseByToken_DuringGC()``
* ``PyType_GetModuleByToken_DuringGC()``
* ``PyType_GetModuleState_DuringGC()``
* ``PyType_GetModule_DuringGC()``
* ``PyUnstable_DumpTraceback()``
* ``PyUnstable_DumpTracebackThreads()``
* ``PyUnstable_ThreadState_ResetStackProtection()``
* ``PyUnstable_ThreadState_SetStackProtection()``


Python 3.14
-----------

.. c:struct:: PyLongLayout

   See `PyLongLayout documentation <https://docs.python.org/dev/c-api/long.html#c.PyLongLayout>`__.

   Not available on the limited C API.

.. c:function:: const PyLongLayout* PyLong_GetNativeLayout(void)

   See `PyLong_GetNativeLayout() documentation  <https://docs.python.org/dev/c-api/long.html#c.PyLong_GetNativeLayout>`__.

   Not available on the limited C API.

.. c:struct:: PyLongExport

   See `PyLongExport documentation <https://docs.python.org/dev/c-api/long.html#c.PyLongExport>`__.

   Not available on the limited C API.

.. c:function:: int PyLong_Export(PyObject *obj, PyLongExport *export_long)

   See `PyLong_Export() documentation  <https://docs.python.org/dev/c-api/long.html#c.PyLong_Export>`__.

   Not available on the limited C API.

.. c:function:: void PyLong_FreeExport(PyLongExport *export_long)

   See `PyLong_FreeExport() documentation  <https://docs.python.org/dev/c-api/long.html#c.PyLong_FreeExport>`__.

   Not available on the limited C API.

.. c:struct:: PyLongWriter

   See `PyLongWriter documentation <https://docs.python.org/dev/c-api/long.html#c.PyLongWriter>`__.

   Not available on the limited C API.

.. c:function:: PyLongWriter* PyLongWriter_Create(int negative, Py_ssize_t ndigits, void **digits)

   See `PyLongWriter_Create() documentation  <https://docs.python.org/dev/c-api/long.html#c.PyLongWriter_Create>`__.

   Not available on the limited C API.

.. c:function:: PyObject* PyLongWriter_Finish(PyLongWriter *writer)

   See `PyLongWriter_Finish() documentation  <https://docs.python.org/dev/c-api/long.html#c.PyLongWriter_Finish>`__.

   Not available on the limited C API.

.. c:function:: void PyLongWriter_Discard(PyLongWriter *writer)

   See `PyLongWriter_Discard() documentation  <https://docs.python.org/dev/c-api/long.html#c.PyLongWriter_Discard>`__.

   Not available on the limited C API.

.. c:function:: int PyLong_IsPositive(PyObject *obj)

   See `PyLong_IsPositive() documentation  <https://docs.python.org/dev/c-api/long.html#c.PyLong_IsPositive>`__.

.. c:function:: int PyLong_IsNegative(PyObject *obj)

   See `PyLong_IsNegative() documentation  <https://docs.python.org/dev/c-api/long.html#c.PyLong_IsNegative>`__.

.. c:function:: int PyLong_IsZero(PyObject *obj)

   See `PyLong_IsZero() documentation  <https://docs.python.org/dev/c-api/long.html#c.PyLong_IsZero>`__.

.. c:function:: int PyLong_GetSign(PyObject *obj, int *sign)

   See `PyLong_GetSign() documentation <https://docs.python.org/dev/c-api/long.html#c.PyLong_GetSign>`__.

.. c:function:: PyObject* PyIter_NextItem(PyObject *sep, PyObject *iterable)

   See `PyIter_NextItem() documentation <https://docs.python.org/dev/c-api/iter.html#c.PyIter_NextItem>`__.

   Not available on limited C API 3.9 and older.

.. c:function:: PyObject* PyBytes_Join(PyObject *sep, PyObject *iterable)

   See `PyBytes_Join() documentation <https://docs.python.org/dev/c-api/bytes.html#c.PyBytes_Join>`__.

.. c:function:: Py_hash_t Py_HashBuffer(const void *ptr, Py_ssize_t len)

   See `Py_HashBuffer() documentation <https://docs.python.org/dev/c-api/hash.html#c.Py_HashBuffer>`__.

.. c:function:: int PyUnicode_Equal(PyObject *str1, PyObject *str2)

   See `PyUnicode_Equal() documentation <https://docs.python.org/dev/c-api/unicode.html#c.PyUnicode_Equal>`__.

.. c:function:: PyUnicodeWriter* PyUnicodeWriter_Create(Py_ssize_t length)

   See `PyUnicodeWriter_Create() documentation <https://docs.python.org/dev/c-api/unicode.html#c.PyUnicodeWriter_Create>`__.

   Not available on the limited C API.

.. c:function:: PyObject* PyUnicodeWriter_Finish(PyUnicodeWriter *writer)

   See `PyUnicodeWriter_Finish() documentation <https://docs.python.org/dev/c-api/unicode.html#c.PyUnicodeWriter_Finish>`__.

   Not available on the limited C API.

.. c:function:: void PyUnicodeWriter_Discard(PyUnicodeWriter *writer)

   See `PyUnicodeWriter_Discard() documentation <https://docs.python.org/dev/c-api/unicode.html#c.PyUnicodeWriter_Discard>`__.

   Not available on the limited C API.

.. c:function:: int PyUnicodeWriter_WriteChar(PyUnicodeWriter *writer, Py_UCS4 ch)

   See `PyUnicodeWriter_WriteChar() documentation <https://docs.python.org/dev/c-api/unicode.html#c.PyUnicodeWriter_WriteChar>`__.

   Not available on the limited C API.

.. c:function:: int PyUnicodeWriter_WriteUCS4(PyUnicodeWriter *writer, const Py_UCS4 *ucs4, Py_ssize_t size)

   See `PyUnicodeWriter_WriteUCS4() documentation <https://docs.python.org/dev/c-api/unicode.html#c.PyUnicodeWriter_WriteUCS4>`__.

   Not available on the limited C API.

.. c:function:: int PyUnicodeWriter_WriteUTF8(PyUnicodeWriter *writer, const char *str, Py_ssize_t size)

   See `PyUnicodeWriter_WriteUTF8() documentation <https://docs.python.org/dev/c-api/unicode.html#c.PyUnicodeWriter_WriteUTF8>`__.

   Not available on the limited C API.

.. c:function:: int PyUnicodeWriter_WriteASCII(PyUnicodeWriter *writer, const char *str, Py_ssize_t size)

   See `PyUnicodeWriter_WriteASCII() documentation <https://docs.python.org/dev/c-api/unicode.html#c.PyUnicodeWriter_WriteASCII>`__.

   Not available on the limited C API.

.. c:function:: int PyUnicodeWriter_WriteWideChar(PyUnicodeWriter *writer, const wchar_t *str, Py_ssize_t size)

   See `PyUnicodeWriter_WriteWideChar() documentation <https://docs.python.org/dev/c-api/unicode.html#c.PyUnicodeWriter_WriteWideChar>`__.

   Not available on the limited C API.

.. c:function:: int PyUnicodeWriter_WriteStr(PyUnicodeWriter *writer, PyObject *obj)

   See `PyUnicodeWriter_WriteStr() documentation <https://docs.python.org/dev/c-api/unicode.html#c.PyUnicodeWriter_WriteStr>`__.

   Not available on the limited C API.

.. c:function:: int PyUnicodeWriter_WriteRepr(PyUnicodeWriter *writer, PyObject *obj)

   See `PyUnicodeWriter_WriteRepr() documentation <https://docs.python.org/dev/c-api/unicode.html#c.PyUnicodeWriter_WriteRepr>`__.

   Not available on the limited C API.

.. c:function:: int PyUnicodeWriter_WriteSubstring(PyUnicodeWriter *writer, PyObject *str, Py_ssize_t start, Py_ssize_t end)

   See `PyUnicodeWriter_WriteSubstring() documentation <https://docs.python.org/dev/c-api/unicode.html#c.PyUnicodeWriter_WriteSubstring>`__.

   Not available on the limited C API.

.. c:function:: int PyUnicodeWriter_Format(PyUnicodeWriter *writer, const char *format, ...)

   See `PyUnicodeWriter_Format() documentation <https://docs.python.org/dev/c-api/unicode.html#c.PyUnicodeWriter_Format>`__.

   Not available on the limited C API.

.. c:function:: int PyLong_AsInt32(PyObject *obj, int32_t *pvalue)

   See `PyLong_AsInt32() documentation <https://docs.python.org/dev/c-api/long.html#c.PyLong_AsInt32>`__.

.. c:function:: int PyLong_AsInt64(PyObject *obj, int64_t *pvalue)

   See `PyLong_AsInt64() documentation <https://docs.python.org/dev/c-api/long.html#c.PyLong_AsInt64>`__.

.. c:function:: int PyLong_AsUInt32(PyObject *obj, uint32_t *pvalue)

   See `PyLong_AsUInt32() documentation <https://docs.python.org/dev/c-api/long.html#c.PyLong_AsUInt32>`__.

.. c:function:: int PyLong_AsUInt64(PyObject *obj, uint64_t *pvalue)

   See `PyLong_AsUInt64() documentation <https://docs.python.org/dev/c-api/long.html#c.PyLong_AsUInt64>`__.

.. c:function:: PyObject* PyLong_FromInt32(int32_t value)

   See `PyLong_FromInt32() documentation <https://docs.python.org/dev/c-api/long.html#c.PyLong_FromInt32>`__.

.. c:function:: PyObject* PyLong_FromInt64(int64_t value)

   See `PyLong_FromInt64() documentation <https://docs.python.org/dev/c-api/long.html#c.PyLong_FromInt64>`__.

.. c:function:: PyObject* PyLong_FromUInt32(uint32_t value)

   See `PyLong_FromUInt32() documentation <https://docs.python.org/dev/c-api/long.html#c.PyLong_FromUInt32>`__.

.. c:function:: PyObject* PyLong_FromUInt64(uint64_t value)

   See `PyLong_FromUInt64() documentation <https://docs.python.org/dev/c-api/long.html#c.PyLong_FromUInt64>`__.

.. c:function:: FILE* Py_fopen(PyObject *path, const char *mode)

   See `Py_fopen() documentation <https://docs.python.org/dev/c-api/sys.html#c.Py_fopen>`__.

.. c:function:: int Py_fclose(FILE *file)

   See `Py_fclose() documentation <https://docs.python.org/dev/c-api/sys.html#c.Py_fclose>`__.

.. c:function:: PyObject* PyConfig_Get(const char *name)

   See `PyConfig_Get() documentation <https://docs.python.org/dev/c-api/init_config.html#c.PyConfig_Get>`__.

   Availability: Python 3.9 and newer.

   Not available on PyPy and not on the limited C API.

.. c:function:: int PyConfig_GetInt(const char *name, int *value)

   See `PyConfig_GetInt() documentation <https://docs.python.org/dev/c-api/init_config.html#c.PyConfig_GetInt>`__.

   Availability: Python 3.9 and newer.

   Not available on PyPy and not on the limited C API.

.. c:function:: int PyUnstable_Object_IsUniquelyReferenced(PyObject *op)

   See `PyUnstable_Object_IsUniquelyReferenced() documentation <https://docs.python.org/dev/c-api/object.html#c.PyUnstable_Object_IsUniquelyReferenced>`__.

   Not available on PyPy. ``Py_REFCNT()`` semantics is different on PyPy.

   Not available on the limited C API.

.. c:function:: int PyUnstable_TryIncRef(PyObject *op)

   See `PyUnstable_TryIncRef() documentation <https://docs.python.org/dev/c-api/object.html#c.PyUnstable_TryIncRef>`__.

   Not available on PyPy. ``Py_REFCNT()`` semantics is different on PyPy.

   Not available on the limited C API.

.. c:function:: void PyUnstable_EnableTryIncRef(PyObject *op)

   See `PyUnstable_EnableTryIncRef() documentation <https://docs.python.org/dev/c-api/object.html#c.PyUnstable_EnableTryIncRef>`__.

   Not available on PyPy. ``Py_REFCNT()`` semantics is different on PyPy.

.. c:function:: PyObject* PyImport_ImportModuleAttr(PyObject *mod_name, PyObject *attr_name)

   See `PyImport_ImportModuleAttr() documentation <https://docs.python.org/dev/c-api/import.html#c.PyImport_ImportModuleAttr>`__.

.. c:function:: PyObject* PyImport_ImportModuleAttrString(const char *mod_name, const char *attr_name)

   See `PyImport_ImportModuleAttrString() documentation <https://docs.python.org/dev/c-api/import.html#c.PyImport_ImportModuleAttrString>`__.

.. c:function:: uint32_t Py_PACK_FULL_VERSION(int major, int minor, int micro, int release_level, int release_serial)

   See `Py_PACK_FULL_VERSION() documentation <https://docs.python.org/dev/c-api/apiabiversion.html#c.Py_PACK_FULL_VERSION>`__.

.. c:function:: uint32_t Py_PACK_VERSION(int major, int minor)

   See `Py_PACK_VERSION() documentation <https://docs.python.org/dev/c-api/apiabiversion.html#c.Py_PACK_VERSION>`__.

Not supported:

* ``PyConfig_Names()``
* ``PyConfig_Set()``
* ``PyInitConfig_AddModule()``
* ``PyInitConfig_Create()``
* ``PyInitConfig_Free()``
* ``PyInitConfig_FreeStrList()``
* ``PyInitConfig_GetError()``
* ``PyInitConfig_GetExitCode()``
* ``PyInitConfig_GetInt()``
* ``PyInitConfig_GetStr()``
* ``PyInitConfig_GetStrList()``
* ``PyInitConfig_HasOption()``
* ``PyInitConfig_SetInt()``
* ``PyInitConfig_SetStr()``
* ``PyInitConfig_SetStrList()``
* ``PyMonitoring_FireBranchLeftEvent()``
* ``PyMonitoring_FireBranchRightEvent()``
* ``PyType_Freeze()``
* ``PyType_GetBaseByToken()``
* ``PyUnicodeWriter_DecodeUTF8Stateful()``
* ``PyUnstable_IsImmortal()``
* ``PyUnstable_Object_EnableDeferredRefcount()``
* ``PyUnstable_Object_IsUniqueReferencedTemporary()``
* ``Py_InitializeFromInitConfig()``


Python 3.13
-----------

.. c:function:: PyObject* Py_GetConstant(unsigned int constant_id)

   See `Py_GetConstant() documentation <https://docs.python.org/dev/c-api/object.html#c.Py_GetConstant>`__.

.. c:function:: int PyDict_GetItemRef(PyObject *p, PyObject *key, PyObject **result)

   See `PyDict_GetItemRef() documentation <https://docs.python.org/dev/c-api/dict.html#c.PyDict_GetItemRef>`__.

.. c:function:: int PyDict_GetItemStringRef(PyObject *p, const char *key, PyObject **result)

   See `PyDict_GetItemStringRef() documentation <https://docs.python.org/dev/c-api/dict.html#c.PyDict_GetItemStringRef>`__.

.. c:function:: PyObject* PyImport_AddModuleRef(const char *name)

   See `PyImport_AddModuleRef() documentation <https://docs.python.org/dev/c-api/import.html#c.PyImport_AddModuleRef>`__.

.. c:function:: int PyObject_GetOptionalAttr(PyObject *obj, PyObject *attr_name, PyObject **result)

   See `PyObject_GetOptionalAttr() documentation <https://docs.python.org/dev/c-api/object.html#c.PyObject_GetOptionalAttr>`__.

.. c:function:: int PyObject_GetOptionalAttrString(PyObject *obj, const char *attr_name, PyObject **result)

   See `PyObject_GetOptionalAttrString() documentation <https://docs.python.org/dev/c-api/object.html#c.PyObject_GetOptionalAttrString>`__.

.. c:function:: int PyObject_HasAttrWithError(PyObject *obj, PyObject *attr_name)

   See `PyObject_HasAttrWithError() documentation <https://docs.python.org/dev/c-api/object.html#c.PyObject_HasAttrWithError>`__.

.. c:function:: int PyObject_HasAttrStringWithError(PyObject *obj, const char *attr_name)

   See `PyObject_HasAttrStringWithError() documentation <https://docs.python.org/dev/c-api/object.html#c.PyObject_HasAttrStringWithError>`__.

.. c:function:: int PyMapping_GetOptionalItem(PyObject *obj, PyObject *key, PyObject **result)

   See `PyMapping_GetOptionalItem() documentation <https://docs.python.org/dev/c-api/mapping.html#c.PyMapping_GetOptionalItem>`__.

.. c:function:: int PyMapping_GetOptionalItemString(PyObject *obj, const char *key, PyObject **result)

   See `PyMapping_GetOptionalItemString() documentation <https://docs.python.org/dev/c-api/mapping.html#c.PyMapping_GetOptionalItemString>`__.

.. c:function:: int PyMapping_HasKeyWithError(PyObject *obj, PyObject *key)

   See `PyMapping_HasKeyWithError() documentation <https://docs.python.org/dev/c-api/mapping.html#c.PyMapping_HasKeyWithError>`__.

.. c:function:: int PyMapping_HasKeyStringWithError(PyObject *obj, const char *key)

   See `PyMapping_HasKeyStringWithError() documentation <https://docs.python.org/dev/c-api/mapping.html#c.PyMapping_HasKeyStringWithError>`__.

.. c:function:: int PyModule_Add(PyObject *module, const char *name, PyObject *value)

   See `PyModule_Add() documentation <https://docs.python.org/dev/c-api/module.html#c.PyModule_Add>`__.

.. c:function:: int PyWeakref_GetRef(PyObject *ref, PyObject **pobj)

   See `PyWeakref_GetRef() documentation <https://docs.python.org/dev/c-api/weakref.html#c.PyWeakref_GetRef>`__.

.. c:function:: int Py_IsFinalizing()

   Return non-zero if the Python interpreter is shutting down, return 0
   otherwise.

   Availability: Python 3.3 and newer, PyPy 7.3 and newer, limited C API 3.13.

   See `Py_IsFinalizing() documentation <https://docs.python.org/dev/c-api/init.html#c.Py_IsFinalizing>`__.

.. c:function:: int PyDict_ContainsString(PyObject *p, const char *key)

   See `PyDict_ContainsString() documentation <https://docs.python.org/dev/c-api/dict.html#c.PyDict_ContainsString>`__.

.. c:function:: int PyLong_AsInt(PyObject *obj)

   See `PyLong_AsInt() documentation <https://docs.python.org/dev/c-api/long.html#c.PyLong_AsInt>`__.

.. c:function:: int PyObject_VisitManagedDict(PyObject *obj, visitproc visit, void *arg)

   See `PyObject_VisitManagedDict() documentation <https://docs.python.org/dev/c-api/object.html#c.PyObject_VisitManagedDict>`__.

   Availability: Python 3.11 and newer.

   Not available on the limited C API.

.. c:function:: void PyObject_ClearManagedDict(PyObject *obj)

   See `PyObject_ClearManagedDict() documentation <https://docs.python.org/dev/c-api/object.html#c.PyObject_ClearManagedDict>`__.

   Availability: Python 3.11 and newer.

   Not available on the limited C API.

.. c:function:: PyThreadState* PyThreadState_GetUnchecked(void)

   See `PyThreadState_GetUnchecked() documentation <https://docs.python.org/dev/c-api/init.html#c.PyThreadState_GetUnchecked>`__.

   Available on Python 3.5.2 and newer. Not available on the limited C API.

.. c:function:: int PyUnicode_EqualToUTF8(PyObject *unicode, const char *str)

   See `PyUnicode_EqualToUTF8() documentation <https://docs.python.org/dev/c-api/unicode.html#c.PyUnicode_EqualToUTF8>`__.

.. c:function:: int PyUnicode_EqualToUTF8AndSize(PyObject *unicode, const char *str, Py_ssize_t size)

   See `PyUnicode_EqualToUTF8AndSize() documentation <https://docs.python.org/dev/c-api/unicode.html#c.PyUnicode_EqualToUTF8AndSize>`__.

.. c:function:: int PyList_Extend(PyObject *list, PyObject *iterable)

   See `PyList_Extend() documentation <https://docs.python.org/dev/c-api/list.html#c.PyList_Extend>`__.

.. c:function:: int PyList_Clear(PyObject *list)

   See `PyList_Clear() documentation <https://docs.python.org/dev/c-api/list.html#c.PyList_Clear>`__.

.. c:function:: int PyDict_Pop(PyObject *dict, PyObject *key, PyObject **result)

   See `PyDict_Pop() documentation <https://docs.python.org/dev/c-api/dict.html#c.PyDict_Pop>`__.

.. c:function:: int PyDict_PopString(PyObject *dict, const char *key, PyObject **result)

   See `PyDict_PopString() documentation <https://docs.python.org/dev/c-api/dict.html#c.PyDict_PopString>`__.

.. c:function:: Py_hash_t Py_HashPointer(const void *ptr)

   See `Py_HashPointer() documentation <https://docs.python.org/dev/c-api/hash.html#c.Py_HashPointer>`__.

   Not available on the limited C API.

.. c:function:: Py_hash_t PyObject_GenericHash(PyObject *obj)

   See `PyObject_GenericHash() documentation <https://docs.python.org/dev/c-api/hash.html#c.PyObject_GenericHash>`__.

.. c:type:: PyTime_t

   A timestamp or duration in nanoseconds, represented as a signed 64-bit
   integer.

   Not available on the limited C API.

.. c:var:: PyTime_t PyTime_MIN

   Minimum value of :c:type:`PyTime_t`.

   Not available on the limited C API.

.. c:var:: PyTime_t PyTime_MAX

   Maximum value of :c:type:`PyTime_t`.

   Not available on the limited C API.

.. c:function:: double PyTime_AsSecondsDouble(PyTime_t t)

   See `PyTime_AsSecondsDouble() documentation <https://docs.python.org/dev/c-api/time.html#c.PyTime_AsSecondsDouble>`__.

   Not available on the limited C API.

.. c:function:: int PyTime_Monotonic(PyTime_t *result)

   See `PyTime_Monotonic() documentation <https://docs.python.org/dev/c-api/time.html#c.PyTime_Monotonic>`__.

   Not available on the limited C API.

.. c:function:: int PyTime_Time(PyTime_t *result)

   See `PyTime_Time() documentation <https://docs.python.org/dev/c-api/time.html#c.PyTime_Time>`__.

   Not available on the limited C API.

.. c:function:: int PyTime_PerfCounter(PyTime_t *result)

   See `PyTime_PerfCounter() documentation <https://docs.python.org/dev/c-api/time.html#c.PyTime_PerfCounter>`__.

   Not available on the limited C API.

.. c:function:: PyObject* PyList_GetItemRef(PyObject *op, Py_ssize_t index)

   See `PyList_GetItemRef() documentation <https://docs.python.org/dev/c-api/list.html#c.PyList_GetItemRef>`__.

.. c:function:: int PyDict_SetDefaultRef(PyObject *d, PyObject *key, PyObject *default_value, PyObject **result)

   See `PyDict_SetDefaultRef() documentation <https://docs.python.org/dev/c-api/dict.html#c.PyDict_SetDefaultRef>`__.

.. c:function:: PyObject* PyType_GetModuleName(PyTypeObject *type)

   See `PyType_GetModuleName() documentation <https://docs.python.org/dev/c-api/type.html#c.PyType_GetModuleName>`__.

.. c:function:: PyObject* PyType_GetFullyQualifiedName(PyTypeObject *type)

   See `PyType_GetFullyQualifiedName() documentation <https://docs.python.org/dev/c-api/type.html#c.PyType_GetFullyQualifiedName>`__.

.. c:function:: PyObject* PyEval_GetFrameLocals(void)

   See `PyEval_GetFrameLocals() documentation <https://docs.python.org/dev/c-api/reflection.html#c.PyEval_GetFrameLocals>`__.

.. c:function:: PyObject* PyEval_GetFrameGlobals(void)

   See `PyEval_GetFrameGlobals() documentation <https://docs.python.org/dev/c-api/reflection.html#c.PyEval_GetFrameGlobals>`__.

.. c:function:: PyObject* PyEval_GetFrameBuiltins(void)

   See `PyEval_GetFrameBuiltins() documentation <https://docs.python.org/dev/c-api/reflection.html#c.PyEval_GetFrameBuiltins>`__.

.. c:macro:: Py_BEGIN_CRITICAL_SECTION(op)
.. c:macro:: Py_END_CRITICAL_SECTION()
.. c:macro:: Py_BEGIN_CRITICAL_SECTION2(a, b)
.. c:macro:: Py_END_CRITICAL_SECTION2()

   See `Py_BEGIN_CRITICAL_SECTION() documentation
   <https://docs.python.org/dev/c-api/synchronization.html#c.Py_BEGIN_CRITICAL_SECTION>`_.

Not supported:

* ``PyErr_FormatUnraisable()``.
* ``PyLong_AsNativeBytes()``
* ``PyLong_FromNativeBytes()``
* ``PyLong_FromUnsignedNativeBytes()``
* ``PyMonitoring_EnterScope()``
* ``PyMonitoring_ExitScope()``
* ``PyMonitoring_FireCRaiseEvent()``
* ``PyMonitoring_FireCReturnEvent()``
* ``PyMonitoring_FireCallEvent()``
* ``PyMonitoring_FireExceptionHandledEvent()``
* ``PyMonitoring_FireJumpEvent()``
* ``PyMonitoring_FireLineEvent()``
* ``PyMonitoring_FirePyResumeEvent()``
* ``PyMonitoring_FirePyReturnEvent()``
* ``PyMonitoring_FirePyStartEvent()``
* ``PyMonitoring_FirePyThrowEvent()``
* ``PyMonitoring_FirePyUnwindEvent()``
* ``PyMonitoring_FirePyYieldEvent()``
* ``PyMonitoring_FireRaiseEvent()``
* ``PyMonitoring_FireReraiseEvent()``
* ``PyMonitoring_FireStopIterationEvent()``
* ``PyMutex_Lock()``
* ``PyMutex_Unlock()``
* ``PyRefTracer_GetTracer()``
* ``PyRefTracer_SetTracer()``
* ``PySys_Audit()``
* ``PySys_AuditTuple()``
* ``PyTime_MonotonicRaw()``
* ``PyTime_PerfCounterRaw()``
* ``PyTime_TimeRaw()``


Python 3.12
-----------

.. c:function:: PyObject* PyFrame_GetVar(PyFrameObject *frame, PyObject *name)

   See `PyFrame_GetVar() documentation <https://docs.python.org/dev/c-api/frame.html#c.PyFrame_GetVar>`__.

   Not available on PyPy nor with the limited C API.

.. c:function:: PyObject* PyFrame_GetVarString(PyFrameObject *frame, const char *name)

   See `PyFrame_GetVarString() documentation <https://docs.python.org/dev/c-api/frame.html#c.PyFrame_GetVarString>`__.

   Not available on PyPy nor with the limited C API.

.. c:function:: PyObject* Py_GetConstantBorrowed(unsigned int constant_id)

   See `Py_GetConstantBorrowed() documentation <https://docs.python.org/dev/c-api/object.html#c.Py_GetConstantBorrowed>`__.


Not supported:

* ``PyCode_AddWatcher()``
* ``PyCode_ClearWatcher()``
* ``PyDict_AddWatcher()``
* ``PyDict_Watch()``
* ``PyErr_DisplayException()``
* ``PyErr_GetRaisedException()``
* ``PyErr_SetRaisedException()``
* ``PyEval_SetProfileAllThreads()``
* ``PyEval_SetTraceAllThreads()``
* ``PyException_GetArgs()``
* ``PyException_SetArgs()``
* ``PyFunction_SetVectorcall()``
* ``PyObject_GetTypeData()``
* ``PyType_AddWatcher()``
* ``PyType_FromMetaclass()`` (implementation too big to be backported)
* ``PyType_Watch()``
* ``PyUnstable_Code_GetExtra()``
* ``PyUnstable_Code_New()``
* ``PyUnstable_Code_NewWithPosOnlyArgs()``
* ``PyUnstable_Code_SetExtra()``
* ``PyUnstable_Eval_RequestCodeExtraIndex()``
* ``PyVectorcall_Call()``
* ``Py_NewInterpreterFromConfig()``


Python 3.11
-----------

.. c:function:: PyObject* PyCode_GetCellvars(PyCodeObject *code)

   See `PyCode_GetCellvars() documentation <https://docs.python.org/dev/c-api/code.html#c.PyCode_GetCellvars>`__.

   Not available on PyPy nor on limited C API 3.10 and older.

.. c:function:: PyObject* PyCode_GetCode(PyCodeObject *code)

   See `PyCode_GetCode() documentation <https://docs.python.org/dev/c-api/code.html#c.PyCode_GetCode>`__.

   Not available on PyPy nor on limited C API 3.10 and older.

.. c:function:: PyObject* PyCode_GetFreevars(PyCodeObject *code)

   See `PyCode_GetFreevars() documentation <https://docs.python.org/dev/c-api/code.html#c.PyCode_GetFreevars>`__.

   Not available on PyPy nor on limited C API 3.10 and older.

.. c:function:: PyObject* PyCode_GetVarnames(PyCodeObject *code)

   See `PyCode_GetVarnames() documentation <https://docs.python.org/dev/c-api/code.html#c.PyCode_GetVarnames>`__.

   Not available on PyPy nor on limited C API 3.10 and older.

.. c:function:: PyObject* PyFrame_GetBuiltins(PyFrameObject *frame)

   See `PyFrame_GetBuiltins() documentation <https://docs.python.org/dev/c-api/frame.html#c.PyFrame_GetBuiltins>`__.

   Not available on PyPy nor on limited C API 3.10 and older.

.. c:function:: PyObject* PyFrame_GetGlobals(PyFrameObject *frame)

   See `PyFrame_GetGlobals() documentation <https://docs.python.org/dev/c-api/frame.html#c.PyFrame_GetGlobals>`__.

   Not available on PyPy.

.. c:function:: int PyFrame_GetLasti(PyFrameObject *frame)

   See `PyFrame_GetLasti() documentation <https://docs.python.org/dev/c-api/frame.html#c.PyFrame_GetLasti>`__.

   Not available on PyPy nor on limited C API 3.10 and older.

.. c:function:: PyObject* PyFrame_GetLocals(PyFrameObject *frame)

   See `PyFrame_GetLocals() documentation <https://docs.python.org/dev/c-api/frame.html#c.PyFrame_GetLocals>`__.

   Not available on PyPy nor on limited C API 3.10 and older.

.. c:function:: void PyThreadState_EnterTracing(PyThreadState *tstate)

   See `PyThreadState_EnterTracing() documentation <https://docs.python.org/dev/c-api/init.html#c.PyThreadState_EnterTracing>`__.

   Not available on PyPy nor on limited C API 3.10 and older.

.. c:function:: void PyThreadState_LeaveTracing(PyThreadState *tstate)

   See `PyThreadState_LeaveTracing() documentation <https://docs.python.org/dev/c-api/init.html#c.PyThreadState_LeaveTracing>`__.

   Not available on PyPy nor on limited C API 3.10 and older.

.. c:function:: int PyFloat_Pack2(double x, unsigned char *p, int le)

   Pack a C double as the IEEE 754 binary16 half-precision format.

   Availability: Python 3.6 and newer.

   Not available on PyPy nor on limited C API.

.. c:function:: int PyFloat_Pack4(double x, unsigned char *p, int le)

   Pack a C double as the IEEE 754 binary32 single precision format.

   Not available on PyPy nor on limited C API.

.. c:function:: int PyFloat_Pack8(double x, unsigned char *p, int le)

   Pack a C double as the IEEE 754 binary64 double precision format.

   Not available on PyPy nor on limited C API.

.. c:function:: double PyFloat_Unpack2(const unsigned char *p, int le)

   Unpack the IEEE 754 binary16 half-precision format as a C double.

   Availability: Python 3.6 and newer.

   Not available on PyPy nor on limited C API.

.. c:function:: double PyFloat_Unpack4(const unsigned char *p, int le)

   Unpack the IEEE 754 binary32 single precision format as a C double.

   Not available on PyPy nor on limited C API.

.. c:function:: double PyFloat_Unpack8(const unsigned char *p, int le)

   Unpack the IEEE 754 binary64 double precision format as a C double.

   Not available on PyPy nor on limited C API.

.. c:function:: PyObject* PyType_GetName(PyTypeObject *type)

   See `PyType_GetName() documentation <https://docs.python.org/dev/c-api/type.html#c.PyType_GetName>`__.

.. c:function:: PyObject* PyType_GetQualName(PyTypeObject *type)

   See `PyType_GetQualName() documentation <https://docs.python.org/dev/c-api/type.html#c.PyType_GetQualName>`__.


Not supported:

* ``PyErr_GetHandledException()``
* ``PyErr_SetHandledException()``
* ``PyFrame_GetGenerator()``
* ``PyType_GetModuleByDef()``
* ``Py_Version`` constant


Python 3.10
-----------

.. c:function:: PyObject* Py_NewRef(PyObject *obj)

   See `Py_NewRef() documentation <https://docs.python.org/dev/c-api/refcounting.html#c.Py_NewRef>`__.

.. c:function:: PyObject* Py_XNewRef(PyObject *obj)

   See `Py_XNewRef() documentation <https://docs.python.org/dev/c-api/refcounting.html#c.Py_XNewRef>`__.

.. c:function:: int Py_Is(PyObject *x, PyObject *y)

   See `Py_Is() documentation <https://docs.python.org/dev/c-api/structures.html#c.Py_Is>`__.

.. c:function:: int Py_IsNone(PyObject *x)

   See `Py_IsNone() documentation <https://docs.python.org/dev/c-api/structures.html#c.Py_IsNone>`__.

.. c:function:: int Py_IsTrue(PyObject *x)

   See `Py_IsTrue() documentation <https://docs.python.org/dev/c-api/structures.html#c.Py_IsTrue>`__.

.. c:function:: int Py_IsFalse(PyObject *x)

   See `Py_IsFalse() documentation <https://docs.python.org/dev/c-api/structures.html#c.Py_IsFalse>`__.

.. c:function:: int PyModule_AddObjectRef(PyObject *module, const char *name, PyObject *value)

   See `PyModule_AddObjectRef() documentation <https://docs.python.org/dev/c-api/module.html#c.PyModule_AddObjectRef>`__.

Not supported:

* ``PyCodec_Unregister()``
* ``PyDateTime_DATE_GET_TZINFO()``
* ``PyDateTime_TIME_GET_TZINFO()``
* ``PyErr_SetInterruptEx()``
* ``PyGC_Disable()``
* ``PyGC_Enable()``
* ``PyGC_IsEnabled()``
* ``PyIter_Send()``
* ``PySet_CheckExact()``
* ``Py_TPFLAGS_DISALLOW_INSTANTIATION`` constant
* ``Py_TPFLAGS_IMMUTABLETYPE`` constant


Python 3.9
----------

PyObject
^^^^^^^^

.. c:function:: void Py_SET_REFCNT(PyObject *ob, Py_ssize_t refcnt)

   See `Py_SET_REFCNT() documentation <https://docs.python.org/dev/c-api/structures.html#c.Py_SET_REFCNT>`__.

.. c:function:: void Py_SET_TYPE(PyObject *ob, PyTypeObject *type)

   See `Py_SET_TYPE() documentation <https://docs.python.org/dev/c-api/structures.html#c.Py_SET_TYPE>`__.

   Not available on Free Threading with limited C API 3.15 or newer (abi3t).

.. c:function:: void Py_SET_SIZE(PyVarObject *ob, Py_ssize_t size)

   See `Py_SET_SIZE() documentation <https://docs.python.org/dev/c-api/structures.html#c.Py_SET_SIZE>`__.

.. c:function:: int Py_IS_TYPE(const PyObject *ob, const PyTypeObject *type)

   See `Py_IS_TYPE() documentation <https://docs.python.org/dev/c-api/structures.html#c.Py_IS_TYPE>`__.

.. c:function:: PyObject* PyObject_CallNoArgs(PyObject *func)

   See `PyObject_CallNoArgs() documentation <https://docs.python.org/dev/c-api/call.html#c.PyObject_CallNoArgs>`__.

.. c:function:: PyObject* PyObject_CallOneArg(PyObject *func, PyObject *arg)

   See `PyObject_CallOneArg() documentation <https://docs.python.org/dev/c-api/call.html#c.PyObject_CallOneArg>`__.

.. c:function:: PyObject* PyObject_Vectorcall(PyObject *callable, PyObject *const *args, size_t nargsf, PyObject *kwnames)

   See `PyObject_Vectorcall() documentation <https://docs.python.org/dev/c-api/call.html#c.PyObject_Vectorcall>`__.

.. c:function:: Py_ssize_t PyVectorcall_NARGS(size_t nargsf)

   See `PyVectorcall_NARGS() documentation <https://docs.python.org/dev/c-api/call.html#c.PyVectorcall_NARGS>`__.

.. c:macro:: PY_VECTORCALL_ARGUMENTS_OFFSET

   See `PY_VECTORCALL_ARGUMENTS_OFFSET documentation <https://docs.python.org/dev/c-api/call.html#PY_VECTORCALL_ARGUMENTS_OFFSET>`__.


PyFrameObject
^^^^^^^^^^^^^

.. c:function:: PyCodeObject* PyFrame_GetCode(PyFrameObject *frame)

   See `PyFrame_GetCode() documentation <https://docs.python.org/dev/c-api/reflection.html#c.PyFrame_GetCode>`__.

   Not available on limited C API 3.8 and older.

.. c:function:: PyFrameObject* PyFrame_GetBack(PyFrameObject *frame)

   See `PyFrame_GetBack() documentation <https://docs.python.org/dev/c-api/reflection.html#c.PyFrame_GetBack>`__.

   Not available on PyPy nor with the limited C API.


PyThreadState
^^^^^^^^^^^^^

.. c:function:: PyFrameObject* PyThreadState_GetFrame(PyThreadState *tstate)

   See `PyThreadState_GetFrame() documentation <https://docs.python.org/dev/c-api/init.html#c.PyThreadState_GetFrame>`__.

   Availability: PyPy 3.11 and newer, and limited C API 3.9.

.. c:function:: PyInterpreterState* PyThreadState_GetInterpreter(PyThreadState *tstate)

   See `PyThreadState_GetInterpreter() documentation <https://docs.python.org/dev/c-api/init.html#c.PyThreadState_GetInterpreter>`__.

   Not available on limited C API 3.8 and older.

.. c:function:: uint64_t PyThreadState_GetID(PyThreadState *tstate)

   See `PyThreadState_GetID() documentation <https://docs.python.org/dev/c-api/init.html#c.PyThreadState_GetID>`__.

   Availability: Python 3.7.

   Not available on PyPy nor on limited C API 3.8 and older.

PyInterpreterState
^^^^^^^^^^^^^^^^^^

.. c:function:: PyInterpreterState* PyInterpreterState_Get(void)

   See `PyInterpreterState_Get() documentation <https://docs.python.org/dev/c-api/init.html#c.PyInterpreterState_Get>`__.

   Not available on limited C API 3.8 and older on Unix.

   Not available in stable ABI 3.9 and older on Windows.


GC protocol
^^^^^^^^^^^

.. c:function:: int PyObject_GC_IsTracked(PyObject* obj)

   See `PyObject_GC_IsTracked() documentation <https://docs.python.org/dev/c-api/gcsupport.html#c.PyObject_GC_IsTracked>`__.

   Not available on PyPy nor on limited C API 3.9 and older.

.. c:function:: int PyObject_GC_IsFinalized(PyObject *obj)

   See `PyObject_GC_IsFinalized() documentation <https://docs.python.org/dev/c-api/gcsupport.html#c.PyObject_GC_IsFinalized>`__.

   Availability: Python 3.4. Not available on PyPy nor on limited C API 3.9 and
   older.

Module helper
^^^^^^^^^^^^^

.. c:function:: int PyModule_AddType(PyObject *module, PyTypeObject *type)

   See `PyModule_AddType() documentation <https://docs.python.org/dev/c-api/module.html#c.PyModule_AddType>`__.


Not supported
^^^^^^^^^^^^^

* ``PyObject_VectorcallMethod()``
* ``PyType_FromModuleAndSpec()``
* ``PyType_GetModule()``
* ``PyType_GetModuleState()``
* ``PyVectorcall_CallMethod()``


Python 3.8
----------

Not supported:

* ``PyCode_NewWithPosOnlyArgs()``.


Python 3.7
----------

Not supported:

* ``PyContextToken_CheckExact()``
* ``PyContextToken_CheckExact()``
* ``PyContextVar_CheckExact()``
* ``PyContextVar_Get()``
* ``PyContextVar_New()``
* ``PyContextVar_Reset()``
* ``PyContextVar_Set()``
* ``PyContext_AddWatcher()``
* ``PyContext_CheckExact()``
* ``PyContext_ClearWatcher()``
* ``PyContext_Copy()``
* ``PyContext_CopyCurrent()``
* ``PyContext_Enter()``
* ``PyContext_Exit()``
* ``PyContext_New()``
* ``PyImport_GetModule()``
* ``PyInterpreterState_GetID()``
* ``PyOS_AfterFork_Child()``
* ``PyOS_AfterFork_Parent()``
* ``PyOS_BeforeFork()``
* ``PySlice_AdjustIndices()``
* ``PySlice_Unpack()``
* ``PyThread_tss_alloc()``
* ``PyThread_tss_create()``
* ``PyThread_tss_delete()``
* ``PyThread_tss_free()``
* ``PyThread_tss_get()``
* ``PyThread_tss_is_created()``
* ``PyThread_tss_set()``
* ``PyTimeZone_FromOffset()``
* ``PyTimeZone_FromOffsetAndName()``
* ``PyTraceMalloc_Track()``
* ``PyTraceMalloc_Untrack()``
* ``Py_RETURN_RICHCOMPARE()``
* ``Py_UNREACHABLE`` macro


Python 3.6
----------

Not supported:

* ``PyErr_ResourceWarning()``.
* ``PyErr_SetImportErrorSubclass()``.
* ``PyOS_FSPath()``.
* ``Py_FinalizeEx()``.


Python 3.5
----------

.. c:macro:: Py_SETREF(op, op2)

.. c:macro:: Py_XSETREF(op, op2)

Not supported:

* ``PyCodec_NameReplaceErrors()``
* ``PyErr_FormatV()``
* ``PyExc_RecursionError``
* ``PyMem_Calloc()``
* ``PyMem_RawCalloc()``
* ``PyModule_ExecDef()``
* ``PyModule_FromDefAndSpec()``
* ``PyModule_FromDefAndSpec2()``
* ``PyNumber_InPlaceMatrixMultiply()``
* ``PyNumber_MatrixMultiply()``
* ``PyObject_Calloc()``
* ``Py_DecodeLocale()``
* ``Py_EncodeLocale()``


Python 3.4
----------

.. c:macro:: Py_UNUSED(name)

   See `Py_UNUSED() documentation <https://docs.python.org/dev/c-api/intro.html#c.Py_UNUSED>`__.

Not supported:

* ``PyObject_LengthHint()``
* ``PyStructSequence_InitType2()``
* ``PyType_GetSlot()``
* ``Py_SetStandardStreamEncoding()``


Python 3.3
----------

Not supported:

* ``PyMemoryView_FromMemory()``
* ``PyUnicode_AsUCS4()``
* ``PyUnicode_AsUCS4Copy()``
* ``PyUnicode_CopyCharacters()``
* ``PyUnicode_FindChar()``
* ``PyUnicode_FromKindAndData()``
* ``PyUnicode_GET_LENGTH()``
* ``PyUnicode_GetLength()``
* ``PyUnicode_New()``
* ``PyUnicode_ReadChar()``
* ``PyUnicode_Substring()``
* ``PyUnicode_WriteChar()``


Python 3.2
----------

Not supported:

* ``Py_VA_COPY``.
* ``PySys_SetArgvEx()``.
* ``PyLong_AsLongLongAndOverflow()``.
* ``PyErr_NewExceptionWithDoc()``.


Python 3.1
----------

Not supported:

* ``PyCapsule_CheckExact()``
* ``PyCapsule_GetContext()``
* ``PyCapsule_GetDestructor()``
* ``PyCapsule_GetName()``
* ``PyCapsule_GetPointer()``
* ``PyCapsule_Import()``
* ``PyCapsule_IsValid()``
* ``PyCapsule_New()``
* ``PyCapsule_SetContext()``
* ``PyCapsule_SetDestructor()``
* ``PyCapsule_SetName()``
* ``PyCapsule_SetPointer()``
* ``PyOS_string_to_double()``


Python 3.0
----------

There are too many changes compared to Python 2.7, but it's no longer useful
to document them.
