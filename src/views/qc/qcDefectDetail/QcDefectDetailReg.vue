<template>
    <div class="defect-container" :aria-busy="initializing || loading">
        <div v-if="!initializing && !initialized" class="text-red-500">조회에 실패했습니다. 팝업을 닫고 다시 열어주세요.</div>

        <div class="defect-layout" :inert="initializing || !initialized || loading">

            <!-- ============================ -->
            <!-- 좌측 : 기본 품목정보 -->
            <!-- ============================ -->
            <div class="defect-left">
                <div class="field-grid">
                     <FloatLabel variant="on">
                        <InputText
                            id="testNo"
                            v-model="form.testNo"
                            class="w-full"
                            @keydown.enter="searchTestNo"
                        />
                        <label for="testNo">시험번호</label>
                    </FloatLabel>

                    <Button label="조회" icon="pi pi-search" severity="secondary" outlined style="width: 85px; justify-self: start;"  @click="searchTestNo" />
                    <FloatLabel variant="on">
                        <DatePicker
                            id="occurDate"
                            v-model="form.occurDate"
                            dateFormat="yy-mm-dd"
                            showIcon
                            class="w-full"
                        />
                        <label for="occurDate">발생일자</label>
                    </FloatLabel>

                    <FloatLabel variant="on">
                        <InputText
                            id="customerName"
                            v-model="form.customerName"
                            class="w-full auto-field"
                        />
                        <label for="customerName">업체명</label>
                    </FloatLabel>
                    <FloatLabel variant="on">
                        <Select
                            id="itemTypeCd"
                            v-model="form.itemTypeCd"
                            :options="itemTypeCds"
                            optionLabel="codeNm"
                            optionValue="code"
                            class="w-full"
                            showClear
                        />
                        <label for="itemTypeCd">품목구분</label>
                    </FloatLabel>
                    <FloatLabel variant="on" >
                        <InputText
                            id="detailType"
                            v-model="form.detailType"
                            class="w-full"
                        />
                        <label for="detailType">상세분류</label>
                    </FloatLabel>
                    <FloatLabel variant="on" class="span-2">
                        <InputText
                            id="causeDeptName"
                            v-model="form.causeDeptName"
                            class="w-full"
                        />
                        <label for="causeDeptName">문제유발부서</label>
                    </FloatLabel>

                    <FloatLabel variant="on" class="span-2">
                        <InputText
                            id="causeCompanyName"
                            v-model="form.causeCompanyName"
                            class="w-full"
                        />
                        <label for="causeCompanyName">문제유발업체</label>
                    </FloatLabel>

                    <FloatLabel variant="on" class="span-2">
                        <InputText
                            id="itemName"
                            v-model="form.itemName"
                            class="w-full auto-field"
                        />
                        <label for="itemName">품목명</label>
                    </FloatLabel>

                    <FloatLabel variant="on" class="span-2">
                        <InputText
                            id="makeNo"
                            v-model="form.makeNo"
                            class="w-full auto-field"
                        />
                        <label for="makeNo">제조번호</label>
                    </FloatLabel>
                    <FloatLabel variant="on" class="span-2">
                        <InputText
                            id="lotNo"
                            v-model="form.lotNo"
                            class="w-full auto-field"
                        />
                        <label for="lotNo">LOT번호</label>
                    </FloatLabel>
                </div>

            </div>

            <!-- ============================ -->
            <!-- 중앙 : 불량 상세정보 -->
            <!-- ============================ -->
            <div class="defect-center">
                <div class="field-grid">
                    <FloatLabel variant="on">
                        <InputText
                            id="discoverName"
                            v-model="form.discoverName"
                            class="w-full"
                        />
                        <label for="discoverName">발견자</label>
                    </FloatLabel>
                    <FloatLabel variant="on">
                        <InputText
                            id="judgeName"
                            v-model="form.judgeName"
                            class="w-full"
                        />
                        <label for="judgeName">판정자</label>
                    </FloatLabel>
                    <FloatLabel variant="on">
                        <DatePicker
                            id="resolveDate"
                            v-model="form.resolveDate"
                            dateFormat="yy-mm-dd"
                            showIcon
                            class="w-full"
                        />
                        <label for="resolveDate">해결일</label>
                    </FloatLabel>
                    <FloatLabel variant="on">
                        <InputText
                            id="salesManagerId"
                            v-model="form.salesManagerId"
                            class="w-full"
                        />
                        <label for="salesManagerId">영업담당자</label>
                    </FloatLabel>
                    <FloatLabel variant="on">
                        <Select
                            id="defectTypeCd"
                            v-model="form.defectTypeCd"
                            :options="defectTypeCds"
                            optionLabel="codeNm"
                            optionValue="code"
                            class="w-full"
                            showClear
                            readonly
                        />
                        <label for="defectTypeCd">불량유형</label>
                    </FloatLabel>
                    <FloatLabel variant="on">
                        <Select
                            id="detailGb"
                            v-model="form.defectGb"
                            :options="defectGbs"
                            optionLabel="codeNm"
                            optionValue="code"
                            class="w-full"
                            showClear
                        />
                        <label for="detailGb">불량구분</label>
                    </FloatLabel>
                    <FloatLabel variant="on">
                        <Select
                            id="consultYn"
                            v-model="form.consultYn"
                            :options="consultYns"
                            optionLabel="codeNm"
                            optionValue="code"
                            class="w-full"
                            showClear
                        />
                        <label for="consultYn">협의여부</label>
                    </FloatLabel>
                    <FloatLabel variant="on" class="span-2">
                        <Textarea
                            id="defectContent"
                            v-model="form.defectContent"
                            rows="4"
                            class="w-full defect-textarea"
                            style="resize: none;"
                        />
                        <label for="defectContent">불량내용</label>
                    </FloatLabel>

                    <FloatLabel variant="on" class="span-2">
                        <Textarea
                            id="defectCause"
                            v-model="form.defectCause"
                            rows="4"
                            class="w-full defect-textarea"
                            style="resize: none;"
                        />
                        <label for="defectCause">불량원인</label>
                    </FloatLabel>

                    <FloatLabel variant="on" class="span-2">
                        <Textarea
                            id="defectAction"
                            v-model="form.defectAction"
                            rows="4"
                            class="w-full defect-textarea"
                            style="resize: none;"
                        />
                        <label for="defectAction">불량조치</label>
                    </FloatLabel>
                </div>
            </div>
            <!-- ============================ -->
            <!-- 우측 : 불량사진 및 빈도수 -->
            <!-- ============================ -->
            <div class="defect-right">
                <Fieldset legend="불량사진" class="photo-fieldset">
                    <div class="photo-area" @dragover.prevent @drop.prevent="dropImage" >
                        <!-- 이미지 미리보기 -->
                        <template v-if="imageUrl">
                            <Image :src="imageUrl" alt="불량사진" preview class="defect-image" imageClass="preview-image" />
                            <Button icon="pi pi-times" severity="danger" rounded size="small" class="remove-image-btn" @click="removeImage" />
                        </template>
                        <!-- 이미지 미등록 -->
                        <div
                            v-else
                            class="upload-placeholder"
                            @click="openFileDialog"
                        >
                            <i class="pi pi-image upload-icon"></i>
                            <span class="upload-title">
                                불량사진을 등록해주세요.
                            </span>
                            <span class="upload-description">
                                클릭 또는 사진을 드래그하여 등록
                            </span>
                        </div>
                    </div>

                    <input ref="fileInput" type="file" accept="image/*" multiple hidden @change="selectImage" />

                    <div class="photo-buttons">
                        <Button :label="imageUrl ? '사진 변경' : '사진 등록'" icon="pi pi-upload" severity="secondary" outlined size="small" @click="openFileDialog" />
                        <Button label="삭제" icon="pi pi-trash" severity="danger" outlined size="small" :disabled="!imageUrl" @click="removeImage" />
                        <Button v-if="hasOriginalImage && form.imageAction !== 'KEEP'" label="복원" icon="pi pi-undo" severity="secondary" outlined size="small" @click="restoreImage" />
                    </div>
                    <div v-if="form.imageAction !== 'KEEP'" class="image-status" role="status">
                        <span v-if="form.imageAction === 'DELETE'" class="text-red-500">저장 시 기존 사진이 삭제됩니다.</span>
                        <span v-else class="text-blue-500">{{ hasOriginalImage ? '저장 시 기존 사진이 변경됩니다.' : '저장 시 신규 사진이 등록됩니다.' }}</span>
                    </div>
                    <!-- 추가 첨부파일 : 대표 사진(SEQ 1)을 제외한 파일 -->
                    <div class="attachment-area" @dragover.prevent @drop.prevent="dropAttachFiles">
                        <div class="attachment-header">
                            <span class="attachment-title">추가 첨부파일 ({{ attachmentCount }}건)</span>
                            <Button label="파일 추가" icon="pi pi-plus" severity="secondary" outlined size="small" @click="openAttachFileDialog" />
                        </div>
                        <input ref="attachFileInput" type="file" multiple hidden @change="selectAttachFiles" />
                        <div v-if="!attachmentRows.length" class="attachment-empty">
                            추가 파일을 선택하거나 여기에 드래그하세요.
                        </div>
                        <div v-else class="attachment-list">
                            <div v-for="row in attachmentRows" :key="row.key" class="attachment-row">
                                <i class="pi pi-file attachment-icon" aria-hidden="true"></i>
                                <div class="attachment-file-info">
                                    <div class="attachment-name" :class="{ 'attachment-deleted': row.deleted }" :title="row.fileName">{{ row.fileName }}</div>
                                    <div class="attachment-file-status">
                                        <span v-if="row.deleted" class="text-red-500">삭제 예정</span>
                                        <span v-else-if="row.isNew" class="text-blue-500">신규</span>
                                        <span v-else>등록 완료</span>
                                        <span v-if="row.fileSize != null"> · {{ formatAttachSize(row.fileSize) }}</span>
                                    </div>
                                </div>
                                <Button v-if="!row.deleted" icon="pi pi-download" text rounded size="small" severity="secondary"
                                    aria-label="첨부파일 다운로드" title="다운로드"
                                    :loading="downloadingKeys.includes(row.key)" @click="downloadAttachFile(row)" />
                                <Button v-if="row.deleted" icon="pi pi-undo" text rounded size="small" severity="secondary"
                                    aria-label="첨부파일 삭제 취소" title="삭제 취소" @click="restoreAttachFile(row)" />
                                <Button v-else icon="pi pi-trash" text rounded size="small" severity="danger"
                                    aria-label="첨부파일 삭제" title="삭제" @click="removeAttachFile(row)" />
                            </div>
                        </div>
                        <div v-if="newAttachFiles.length || deleteFileSeqs.length" class="attachment-file-status">
                            저장 시 추가 및 삭제 내역이 반영됩니다.
                        </div>
                    </div>
                </Fieldset>

                <!-- 불량 빈도수 -->
                <div class="frequency-area">
                    <div v-for="card in frequencyCards" :key="card.itemKey" class="frequency-card">
                        <div class="frequency-label">{{ card.label }}</div>
                        <div class="frequency-count-grid">
                            <div class="frequency-count-item">
                                <div class="frequency-count-label">품목수</div>
                                <div class="frequency-value item-count">{{ formatCount(frequency[card.itemKey]) }} <span>건</span></div>
                            </div>
                            <div class="frequency-count-item">
                                <div class="frequency-count-label">불량 건수</div>
                                <div class="frequency-value">{{ formatCount(frequency[card.defectKey]) }} <span>건</span></div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- ============================ -->
        <!-- 하단 버튼 영역 -->
        <!-- ============================ -->
        <div class="footer-area">
            <div class="footer-left">
                <Button label="저장" icon="pi pi-save" severity="success" :loading="loading" :disabled="!initialized || initializing" @click="saveInfo" />
                <Button label="일일품질이슈 (EXCEL)" icon="pi pi-file-excel" severity="success" outlined @click="downloadExcel('D')" />
                <Button label="SCAR (EXCEL)" icon="pi pi-file-excel" severity="success" outlined @click="downloadExcel('S')" />
                <Button label="삭제" severity="danger" outlined @click="deleteDefect" />
            </div>
            <Button label="닫기" icon="pi pi-times" severity="secondary" outlined @click="close" />
        </div>

    </div>
</template>

<script setup>
import { ApiCommon } from '@/api/apiCommon';
import { ApiQc } from '@/api/apiQc';
import { useAlertStore } from '@/stores/alert';
import { isEmpty, todayKST } from '@/util/common';
import { handleApiError } from '@/util/errorHandler';
import { computed, inject, nextTick, onBeforeUnmount, onMounted, reactive, ref, watch } from 'vue';

const {vSuccess, vWarning, vInfo} = useAlertStore()
const dialogRef = inject('dialogRef')
const loading = ref(false)
const initializing = ref(true)
const initialized = ref(false)
// ============================
// 기본정보
// ============================
const form = reactive({
    qcDefectId: null,
    testNo: '',
    discoverName: '',
    judgeName: '',
    occurDate: todayKST(),
    customerName: '',
    resolveDate: todayKST(),
    salesManagerId: null,
    itemTypeCd: '',
    defectGb: null,
    detailType: '',
    defectTypeCd: null,
    consultYn: null,
    consultMemo: '',
    causeDeptName: '',
    causeCompanyName: '',
    itemCd: '',
    itemName: '',
    makeNo: '',
    lotNo: '',
    defectContent: '',
    defectCause: '',
    defectAction: '',
    attachFileId: null,
    seq: 1,
    imageAction: 'KEEP'
})

// ============================
// 불량 빈도수
// ============================
const frequency = reactive({
    sameItemSameTypeItemCnt: 0,
    sameItemSameTypeDefectCnt: 0,
    sameItemAllTypeItemCnt: 0,
    sameItemAllTypeDefectCnt: 0,
    allItemSameTypeItemCnt: 0,
    allItemSameTypeDefectCnt: 0
})
const frequencyCards = [
    { label: '동일 제품 / 동일 유형 불량 빈도수', itemKey: 'sameItemSameTypeItemCnt', defectKey: 'sameItemSameTypeDefectCnt' },
    { label: '동일 제품 / 모든 불량 빈도수', itemKey: 'sameItemAllTypeItemCnt', defectKey: 'sameItemAllTypeDefectCnt' },
    { label: '모든 제품 / 동일 유형 불량 빈도수', itemKey: 'allItemSameTypeItemCnt', defectKey: 'allItemSameTypeDefectCnt' }
]
const formatCount = value => Number(value ?? 0).toLocaleString()
const setFrequency = (data = {}) => {
    for (const key of Object.keys(frequency)) {
        frequency[key] = Number(data?.[key] ?? 0)
    }
}

// ============================
// 협의여부
// ============================
const consultYns = ref([
    { code: '01', codeNm: '단발성' },
    { code: '02', codeNm: '연속성' },
    { code: '03', codeNm: '해당없음' }
])

const defectGbs = ref([])

// 불량구분에 따른 불량유형
const defectTypeCds = computed(() => {
    return allDefectTypeList.value.filter(
        row => row.itemTypeCd === form.itemTypeCd
    )
})

// ============================
// 이미지 관리
// ============================
const fileInput = ref(null)
const imageFile = ref(null)
const imageUrl = ref('')
const originalImageUrl = ref('')
const hasOriginalImage = computed(() => !!originalImageUrl.value)
const itemTypeCds = ref([])
let objectUrl = null
let originalObjectUrl = null
let disposed = false

const openFileDialog = () => {
    fileInput.value?.click()
}

const selectImage = (event) => {
    const files = Array.from(event.target.files || [])
    selectRepresentativeFiles(files)

    event.target.value = ''
}

const dropImage = (event) => {
    selectRepresentativeFiles(Array.from(event.dataTransfer.files || []))
}

// 여러 사진 선택 시 첫 번째 파일만 대표 이미지로 지정
const selectRepresentativeFiles = (files) => {
    if (!files.length) return
    if (setImage(files[0])) {
        addAttachFiles(files.slice(1))
    }
}

const setImage = (file) => {
    if (!file.type.startsWith('image/')) {
        vWarning('이미지 파일만 등록할 수 있습니다.')
        return
    }
    if (file.size > 10 * 1024 * 1024) {
        vWarning('사진은 10MB 이하만 등록할 수 있습니다.')
        return
    }

    clearObjectUrl()

    imageFile.value = file
    objectUrl = URL.createObjectURL(file)
    imageUrl.value = objectUrl
    form.imageAction = 'SAVE'
    return true
}

const clearObjectUrl = () => {
    if (objectUrl) {
        URL.revokeObjectURL(objectUrl)
        objectUrl = null
    }
}

const deleteDefect = async () =>{
    if (isEmpty(form.qcDefectId)) {
        vWarning('삭제할 불량내역이 없습니다.')
        return
    }

    if(!confirm('정말 삭제하시겠습니까?')){
        return;
    }
    const res = await ApiQc.deleteDefect(form.qcDefectId)
    vSuccess('삭제되었습니다.')
    closeDialog()
}

const removeImage = () => {
    clearObjectUrl()
    imageFile.value = null
    imageUrl.value = ''
    form.imageAction = hasOriginalImage.value ? 'DELETE' : 'KEEP'
    if (fileInput.value) fileInput.value.value = ''
}

const restoreImage = () => {
    clearObjectUrl()
    imageFile.value = null
    imageUrl.value = originalImageUrl.value
    form.imageAction = 'KEEP'
    if (fileInput.value) fileInput.value.value = ''
}

const setOriginalImage = (url) => {
    originalImageUrl.value = url || ''
    restoreImage()
}

// 저장된 불량사진 조회
const getOriginalImage = async () => {
    if (originalObjectUrl) URL.revokeObjectURL(originalObjectUrl)
    originalObjectUrl = null
    setOriginalImage('')
    if (!form.attachFileId) return

    try {
        const res = await ApiCommon.download(form.attachFileId, 1)
        const blob = res instanceof Blob ? res : res?.data
        if (disposed) return
        if (!(blob instanceof Blob) || !blob.size || !blob.type.startsWith('image/')) {
            throw new Error('이미지 응답이 올바르지 않습니다.')
        }
        originalObjectUrl = URL.createObjectURL(blob)
        setOriginalImage(originalObjectUrl)
    } catch (err) {
        if (!disposed) vWarning('기존 불량사진을 불러오지 못했습니다.')
    }
}

// ============================
// 추가 첨부파일 관리 (SEQ 2 이상)
// ============================
const attachFileInput = ref(null)
const attachFiles = ref([])
const newAttachFiles = ref([])
const deleteFileSeqs = ref([])
const downloadingKeys = ref([])
let newAttachKey = 0

const attachmentRows = computed(() => [
    ...attachFiles.value.map(file => ({
        ...file,
        key: `saved-${file.seq}`,
        isNew: false,
        deleted: deleteFileSeqs.value.includes(file.seq)
    })),
    ...newAttachFiles.value.map(row => ({
        ...row,
        fileName: row.file.name,
        fileSize: row.file.size,
        isNew: true,
        deleted: false
    }))
])
const attachmentCount = computed(() => attachmentRows.value.filter(row => !row.deleted).length)

const openAttachFileDialog = () => {
    attachFileInput.value?.click()
}

const selectAttachFiles = (event) => {
    addAttachFiles(Array.from(event.target.files || []))
    event.target.value = ''
}

const dropAttachFiles = (event) => {
    addAttachFiles(Array.from(event.dataTransfer.files || []))
}

const addAttachFiles = (files) => {
    const emptyFiles = []
    for (const file of files) {
        if (!file.size) {
            emptyFiles.push(file.name)
            continue
        }
        newAttachFiles.value.push({
            key: `new-${++newAttachKey}`,
            file
        })
    }
    if (emptyFiles.length) vWarning(`빈 파일은 등록할 수 없습니다: ${emptyFiles.join(', ')}`)
}

// 상세조회 API의 fileList에서 대표 사진을 제외한 파일만 관리
const setAttachFiles = (fileList = []) => {
    attachFiles.value = fileList
        .map(file => ({ ...file, seq: Number(file.seq) }))
        .filter(file => Number.isInteger(file.seq) && file.seq > 1)
        .sort((a, b) => a.seq - b.seq)
    newAttachFiles.value = []
    deleteFileSeqs.value = []
}

const removeAttachFile = (row) => {
    if (row.isNew) {
        newAttachFiles.value = newAttachFiles.value.filter(file => file.key !== row.key)
    } else if (!deleteFileSeqs.value.includes(row.seq)) {
        deleteFileSeqs.value.push(row.seq)
    }
}

const restoreAttachFile = (row) => {
    deleteFileSeqs.value = deleteFileSeqs.value.filter(seq => seq !== row.seq)
}

const formatAttachSize = (size) => {
    const bytes = Number(size)
    if (!Number.isFinite(bytes) || bytes < 0) return ''
    if (bytes < 1024) return `${bytes} B`
    if (bytes < 1024 * 1024) return `${(bytes / 1024).toFixed(1)} KB`
    return `${(bytes / (1024 * 1024)).toFixed(1)} MB`
}

const downloadAttachFile = async (row) => {
    if (row.deleted || downloadingKeys.value.includes(row.key)) return
    downloadingKeys.value.push(row.key)
    try {
        let blob
        if (row.isNew) {
            blob = row.file
        } else {
            if (!form.attachFileId) {
                vWarning('첨부파일 정보가 없습니다.')
                return
            }
            const res = await ApiCommon.download(form.attachFileId, row.seq)
            blob = res instanceof Blob ? res : res?.data
        }
        if (!(blob instanceof Blob) || !blob.size) {
            vWarning('첨부파일을 다운로드할 수 없습니다.')
            return
        }
        if (disposed) return
        const url = URL.createObjectURL(blob)
        const a = document.createElement('a')
        a.href = url
        a.download = row.fileName || '첨부파일'
        document.body.appendChild(a)
        try {
            a.click()
        } finally {
            a.remove()
            setTimeout(() => URL.revokeObjectURL(url), 1000)
        }
    } catch (err) {
        if (!disposed) handleApiError(err)
    } finally {
        downloadingKeys.value = downloadingKeys.value.filter(key => key !== row.key)
    }
}

// ============================
// 시험번호 조회
// ============================
const searchTestNo = async () => {
    if (!form.testNo?.trim()) {
        vInfo('시험번호를 입력해주세요.')
        return
    }

    if (form.testNo.length !== 11)  return

    // TODO : 시험번호 조회 API 연결
    const res = await ApiQc.getItemTestNoInfo(form.testNo.trim())

    if (!res) {
        vWarning('조회된 시험번호가 없습니다.')
        return
    }

    if (!['M1', 'M2', 'M3', 'M6', 'M0'].includes(res.itemTypeCd)) {
        vWarning('등록 가능한 품목구분이 아닙니다.')
        return
    }

    form.customerName = res.customerName
    form.itemTypeCd = res.itemTypeCd
    form.itemCd = res.itemCd
    form.itemName = res.itemName
    form.makeNo = res.makeNo
    form.lotNo = res.lotNo
}

// ============================
// 불량 빈도수 조회
// ============================
let frequencyRequestId = 0
const getFrequency = async () => {
    const requestId = ++frequencyRequestId
    setFrequency()
    if (!form.itemCd && !form.defectTypeCd) return
    try {
        const res = await ApiQc.getQcDefectCount({
            itemCd: form.itemCd || null,
            defectTypeCd: form.defectTypeCd || null
        })
        if (!disposed && requestId === frequencyRequestId) setFrequency(res)
    } catch (err) {
        if (!disposed && requestId === frequencyRequestId) handleApiError(err)
    }
}

// 발생일자 변경 시 해결일 동일 적용
watch(() => form.occurDate,
    (newValue) => {
        form.resolveDate = newValue
            ? new Date(newValue)
            : null
    }
)

// 품목 또는 불량유형 변경 시 빈도수 조회
watch([() => form.itemCd, () => form.defectTypeCd], () => {
    if (initializing.value || !initialized.value) return
    getFrequency()
})

// ============================
// 저장
// ============================
const saveInfo = async () => {
    if (loading.value || !initialized.value) return
    if (!form.occurDate) {
        vWarning('발생일자를 입력해주세요.')
        return
    }
    if (!form.itemName) {
        vWarning('품목정보를 입력해주세요.')
        return
    }

    if (!form.defectGb) {
        vWarning('불량구분을 선택해주세요.')
        return
    }

    if (!form.defectTypeCd) {
        vWarning('불량유형을 선택해주세요.')
        return
    }

    if (!form.defectContent?.trim()) {
        vWarning('불량내용을 입력해주세요.')
        return
    }

    if (form.imageAction === 'SAVE' && !imageFile.value) {
        vWarning('등록할 이미지가 없습니다.')
        return
    }

    loading.value = true

    try{
        const formData = new FormData()

        formData.append(
                'data',
                new Blob(
                    [JSON.stringify({
                        qcDefectDetail: {
                            ...form,
                            seq: 1
                        },
                        deleteFileSeqs: deleteFileSeqs.value
                    })],
                    { type: 'application/json' }
                )
            )

        if (form.imageAction === 'SAVE' && imageFile.value) {
            formData.append('file', imageFile.value)
        }

        // 추가 첨부파일은 대표 사진(file)과 별도 multipart 필드(files)로 전송
        for (const row of newAttachFiles.value) {
            formData.append('files', row.file)
        }

        // TODO : 저장 API 연결
        await ApiQc.saveQcDefectDetailInfo(formData)

        vSuccess('저장되었습니다.')

        dialogRef.value.close({
            saved: true
        })
    }catch(err){
        handleApiError(err)
    }finally{
        loading.value = false
    }
}

// ============================
// 엑셀 다운로드
// ============================
const downloadExcel = async (type) => {

    if(!form.qcDefectId){
        vWarning('불량내역 저장 후에 다운로드가 가능합니다.')
        return
    }

    // TODO : 일일품질이슈 엑셀 API 연결
    try {
        const params = {
            qcDefectId: form.qcDefectId,
            type: type,
        }

        const data = await ApiQc.defectDetailDownloadExcel(params)

        const blob = new Blob([data], {
            type: 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet'
        })

        const url = window.URL.createObjectURL(blob)
        const a = document.createElement('a')
        a.href = url
        a.download = type === 'D'? '일일품질이슈.xlsx': 'SCAR 시험일지.xlsx';
        document.body.appendChild(a)
        a.click()
        document.body.removeChild(a)
        window.URL.revokeObjectURL(url)
    } catch(err) {
        handleApiError(err)
    }
}

// ============================
// 팝업 닫기
// ============================
const close = () => {
    dialogRef?.value?.close()
}

const allDefectTypeList = ref([])

onMounted(async () => {
    const data = dialogRef?.value?.data
    try {
        itemTypeCds.value = (await ApiCommon.getCodeList('ITEM_TYPE_CD'))
            .filter(i => ['M1', 'M2', 'M3', 'M6', 'M0'].includes(i.code))
        defectGbs.value = await ApiCommon.getCodeList('DEFECT_DETAIL_GB')
        allDefectTypeList.value = await ApiQc.getDefectTCodeList()

        if (data?.qcDefectId) {
            // 상세조회 API 및 imageUrl 응답 필드는 실제 서버 계약에 맞춰 연결
            const res = await ApiQc.getQcDefectDetailInfo(data.qcDefectId)
            if (!res?.qcDefectDetail) {
                vWarning('불량등록 정보를 조회할 수 없습니다.')
                return
            }
            const mst = res.qcDefectDetail
            // 기존 form 필드만 반영
            for (const key of Object.keys(form)) {
                if (key !== 'imageAction' && Object.prototype.hasOwnProperty.call(mst, key)) {
                    form[key] = mst[key]
                }
            }
            form.qcDefectId = data.qcDefectId
            await nextTick()
            form.resolveDate = mst.resolveDate ?? null
            setFrequency(res.defectCount)
            // fileList가 제공되면 대표 사진이 실제로 있을 때만 다운로드
            // 기존 단일 사진 응답(fileList 미제공)도 동일하게 조회
            const hasFileList = Array.isArray(res.fileList)
            setAttachFiles(hasFileList ? res.fileList : [])
            form.seq = 1
            if (!hasFileList || res.fileList.some(file => Number(file.seq) === 1)) {
                await getOriginalImage()
            }
        } else {
            form.occurDate = todayKST()
            form.resolveDate = todayKST()
            setOriginalImage('')
            setFrequency()
        }
        initialized.value = true
    } catch (err) {
        handleApiError(err)
    } finally {
        initializing.value = false
    }
})

onBeforeUnmount(() => {
    disposed = true
    frequencyRequestId++
    if (originalObjectUrl) URL.revokeObjectURL(originalObjectUrl)
    originalObjectUrl = null
    clearObjectUrl()
})

const closeDialog = () =>{
    dialogRef.value.close()
}
</script>

<style scoped>

.defect-container {
    display: flex;
    flex-direction: column;
    width: 100%;
    padding: 12px 4px 0;
    gap: 20px;
}

/* 전체 3단 구성 */
.defect-layout {
    display: grid;
    grid-template-columns:
        minmax(0, 1fr)
        minmax(0, 1.5fr)
        minmax(0, 1.15fr);
    gap: 24px;
    align-items: start;
}
.defect-left,
.defect-center,
.defect-right {
    min-width: 0;
}

/* 입력 필드 */
.field-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    column-gap: 12px;
    row-gap: 20px;
}

.span-2 {
    grid-column: span 2;
}

.field-grid :deep(.p-floatlabel) {
    min-width: 0;
}

.field-grid :deep(.p-inputtext),
.field-grid :deep(.p-select),
.field-grid :deep(.p-datepicker) {
    width: 100%;
    min-width: 0;
}

.field-grid :deep(.p-floatlabel label) {
    font-size: 13px;
    font-weight: 500;
}

/* 자동조회 항목 */
.auto-field {
    background-color: var(--p-surface-100);
    color: var(--p-text-color);
}

/* 불량내용 / 원인 / 조치 */
.defect-textarea {
    min-height: 100px;
    resize: vertical;
}

/* 사진 영역 */
.defect-right {
    display: flex;
    flex-direction: column;
    gap: 16px;
}

.photo-fieldset {
    min-width: 0;
}

.photo-fieldset :deep(.p-fieldset-legend) {
    font-size: 14px;
    font-weight: 600;
}

.photo-fieldset :deep(.p-fieldset-content) {
    padding: 8px 0 0;
}

.photo-area {
    position: relative;
    display: flex;
    justify-content: center;
    align-items: center;
    width: 100%;
    height: 290px;
    overflow: hidden;
    border: 1px dashed var(--p-content-border-color);
    border-radius: 8px;
    background-color: var(--p-content-background);
}

.upload-placeholder {
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    width: 100%;
    height: 100%;
    gap: 12px;
    cursor: pointer;
}

.upload-icon {
    font-size: 48px;
    color: var(--p-text-muted-color);
}

.upload-title {
    font-size: 14px;
    font-weight: 600;
}

.upload-description {
    font-size: 12px;
    color: var(--p-text-muted-color);
}

.defect-image {
    display: flex;
    justify-content: center;
    align-items: center;
    width: 100%;
    height: 100%;
}

:deep(.preview-image) {
    display: block;
    max-width: 100%;
    max-height: 288px;
    object-fit: contain;
}

.remove-image-btn {
    position: absolute;
    top: 8px;
    right: 8px;
    z-index: 2;
}

.image-status {
    margin-top: 10px;
    font-size: 12px;
    text-align: center;
}

.photo-buttons {
    display: flex;
    justify-content: center;
    gap: 8px;
    margin-top: 12px;
}

/* 추가 첨부파일 */
.attachment-area {
    display: flex;
    flex-direction: column;
    gap: 8px;
    margin-top: 14px;
    padding-top: 12px;
    border-top: 1px solid var(--p-content-border-color);
}

.attachment-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 8px;
    flex-wrap: wrap;
}

.attachment-title {
    font-size: 13px;
    font-weight: 600;
}

.attachment-empty {
    padding: 10px 8px;
    border: 1px dashed var(--p-content-border-color);
    border-radius: 6px;
    text-align: center;
    font-size: 12px;
    color: var(--p-text-muted-color);
}

.attachment-list {
    max-height: 120px;
    overflow-y: auto;
    overflow-x: hidden;
    border: 1px solid var(--p-content-border-color);
    border-radius: 6px;
}

.attachment-row {
    display: flex;
    align-items: center;
    gap: 5px;
    padding: 6px 8px;
    min-width: 0;
}

.attachment-row + .attachment-row {
    border-top: 1px solid var(--p-content-border-color);
}

.attachment-icon {
    flex-shrink: 0;
    color: var(--p-text-muted-color);
}

.attachment-file-info {
    flex: 1;
    min-width: 0;
}

.attachment-name {
    font-size: 12px;
    overflow: hidden;
    white-space: nowrap;
    text-overflow: ellipsis;
}

.attachment-deleted {
    text-decoration: line-through;
    color: var(--p-text-muted-color);
}

.attachment-file-status {
    font-size: 11px;
    color: var(--p-text-muted-color);
}

/* 불량 빈도수 */
.frequency-area {
    display: flex;
    flex-direction: column;
    gap: 10px;
}

.frequency-card {
    display: flex;
    flex-direction: column;
    gap: 6px;
    padding: 12px 14px;
    border: 1px solid var(--p-content-border-color);
    border-radius: 6px;
    background-color: var(--p-content-background);
}
.frequency-label {
    font-size: 13px;
    font-weight: 500;
}
.frequency-count-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 10px;
}
.frequency-count-item { text-align: center; min-width: 0; }
.frequency-count-item + .frequency-count-item { border-left: 1px solid var(--p-content-border-color); }
.frequency-count-label { font-size: 12px; color: var(--p-text-muted-color); }
.frequency-value.item-count { color: var(--p-text-color); }
.frequency-value {
    text-align: center;
    font-size: 24px;
    font-weight: 700;
    color: #0284c7;
    font-variant-numeric: tabular-nums;
}
.frequency-value span {
    font-size: 13px;
    font-weight: 500;
    margin-left: 3px;
}

/* 하단 버튼 */
.footer-area {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 12px;
    padding-top: 16px;
    border-top: 1px solid var(--p-content-border-color);
}
.footer-left {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
}

/* 작은 화면 대응 */
@media (max-width: 1100px) {
    .defect-layout {
        grid-template-columns:
            minmax(0, 1fr)
            minmax(0, 1.5fr);
    }
    .defect-right {
        grid-column: span 2;
        display: grid;
        grid-template-columns: 1fr 1fr;
        align-items: start;
    }
}

@media (max-width: 700px) {
    .defect-layout {
        grid-template-columns: 1fr;
    }
    .defect-right {
        grid-column: auto;
        display: flex;
    }
    .footer-area {
        flex-wrap: wrap;
    }
}

</style>
