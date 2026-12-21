<template>
<Breadcrumb :home="home" :model="items"/>
<form @submit.prevent="srhList" class="space-y-4">
    <Toolbar class="flex flex-wrap mt-2 mb-2 gap-1 w-full"  >
        <template #start>
            <div class="flex flex-wrap items-center gap-2 w-full">
            <DateRangePicker
                v-model:startDate="form.strDate"
                v-model:endDate="form.endDate"
                @change="handleDateChange"
            />
            <FloatLabel variant="on">
                <Select v-model="form.areaCd" :options="areaCds"
                   optionLabel="codeNm"
                   optionValue="code"
                   style="width: 120px"
                />
                <label for="on_label">구역</label>
            </FloatLabel>
            <FloatLabel variant="on">
                <InputText id="on_label1" v-model="form.clientName" />
                <label for="on_label1">납품처명</label>
            </FloatLabel>
            <FloatLabel variant="on">
                <InputText id="on_label" v-model="form.itemName" />
                <label for="on_label">품목명</label>
            </FloatLabel>
            <FloatLabel variant="on">
                <InputText id="on_label1" v-model="form.itemCd" />
                <label for="on_label1">품목코드</label>
            </FloatLabel>
            <FloatLabel variant="on">
                <Select v-model="form.procStatus"
                   :options="procStatuss"
                   optionLabel="codeNm"
                   optionValue="code"
                style="width: 100px"
                />
                <label for="on_label">코팅상태</label>
            </FloatLabel>
            <Button label="검색" icon="pi pi-search" type="submit" class="bg-blue-500 text-white hover:bg-blue-600" />
            </div>
        </template>
    </Toolbar>
</form>
<div class="flex items-center justify-end gap-2 mb-2">
    <Button label="이동요청" severity="secondary"  @click="moveReq"></Button>
    <Button label="엑셀" icon="pi pi-file-excel" severity="success" @click="downloadExcel"></Button>
</div>
<div>
    <DataTable
        ref="dt"
        v-model="first"
        v-model:selection="selectedItem"
        :value="coatingList"
        :loading="loading"
        dataKey="workProcId"
        paginator :rows="20"
        :rowsPerPageOptions="[20,30,40]"
        scrollHeight="700px"
        scrollable
        showGridlines
        tableStyle="w-full; table-layout: fixed;"
        class="my-table"
        >
        <Column header="No" headerStyle="width:30px; min-width:40px; text-align:center" bodyStyle="text-align:center">
            <template #body="slotProps">
                {{ slotProps.index + 1 + first }}
            </template>
        </Column>
        <Column selectionMode="multiple" headerStyle="width: 3rem" style="text-align: center;" />
        <Column field="poNo"            header="PO NO"    :style="{ width: '130px', textAlign: 'center'}" ></Column>
        <Column field="areaName"        header="구역"       :style="{ width: '100px', textAlign: 'center'}" ></Column>
        <Column field="procOrderDate"   header="코팅지시일"  :style="{ width: '110px', textAlign: 'center'}" >
            <template #body="slotProps">
                <div @click="selectRowClick(slotProps.data)" class="clickable-cell" style="text-decoration: underline; cursor: pointer;">
                    {{ slotProps.data.procOrderDate }}
                </div>
            </template>
        </Column>
        <Column
            field="lotNo"
            header="LOT번호"
            :style="{ width: '180px', textAlign: 'center' }"
            bodyStyle="white-space:pre-line; overflow-wrap:anywhere; word-break:break-word; text-align:center"
        >
            <template #body="{ data }">
                {{ data.lotNo?.replace(/!!/g, '\n').replace(/\^/g, ' ') ?? '' }}
            </template>
        </Column>
        <Column field="makeNo"      header="제조번호"  :style="{ width: '150px', textAlign: 'center'}" />
        <Column field="itemCd"      header="품목코드"  :style="{ width: '100px', textAlign: 'center'}" />
        <Column field="itemName"    header="품목명"    :style="{ width: '440px'}" bodyClass="break-words"  ></Column>
        <Column field="orderQty"         header="지시수량"   :style="{ width: '90px', textAlign: 'right'}">
            <template #body="slotProps">{{ Number(slotProps.data.orderQty).toLocaleString() }}</template>
        </Column>
        <Column field="procStatusName"   header="코팅상태"   :style="{ width: '80px', textAlign: 'center'}" >
            <template #body="slotProps">
                {{ slotProps.data.procStatus === '00' ? '작업지시'
                    : slotProps.data.procStatus === '31' ? '코팅중'
                    : slotProps.data.procStatus === '32' ? '코팅완료'
                    : slotProps.data.procStatus === '99' ? '작업취소'
                    : '작업지시' }}
            </template>
        </Column>
        <Column field="moveStatus" header="이동요청" :style="{ width: '80px', textAlign: 'center' }">
        <template #body="slotProps">
            {{ slotProps.data.moveStatus == null ? '미요청' : slotProps.data.moveStatus }}
        </template>
    </Column>
        <Column field="batchStatusName"  header="배치상태"   :style="{ width: '80px', textAlign: 'center'}" />
    </DataTable>
</div>
</template>

<script setup>
import { ApiCommon } from '@/api/apiCommon';
import { ApiProc } from '@/api/apiProc';
import DateRangePicker from '@/components/DateRangePicker.vue';
import { useAlertStore } from '@/stores/alert';
import { minMonth, todayKST } from '@/util/common';
import { handleApiError } from '@/util/errorHandler.js';
import { exportToExcel } from '@/util/exportToExcel';
import { useDialog } from 'primevue';
import { onMounted, reactive, ref } from 'vue';
import MoveReqPop from '../../common/MoveReqPop.vue';
import CoatingPop from './CoatingPop.vue';

const loading = ref(false)
const first = ref(0)
const { vInfo, vWarning} = useAlertStore()
const selectedItem = ref([])
const dialog = useDialog()
const dt = ref(null);
const coatingList = ref([])
const procStatuss = ref([])
const batchStatus = ref([])
const areaCds = ref([])

const form = reactive({
  strDate: minMonth(todayKST(), 2),
  endDate: todayKST(),
  areaCd: '',
  itemCd: '',
  itemName: '',
  clientName: '',
  processState: '',

  procCd : 'PRC003',
})

const handleDateChange = () =>{
}

const selectRowClick = (row) =>{
    // if (!['22', '31', '32', '41', '42', '51', '52'].includes(String(row.batchStatus))) {
    //     return vWarning('제조작업이 완료되어야 시작할 수 있습니다.')
    // }

   dialog.open(CoatingPop, {
        props: {
            header: '코팅지시 및 기록',
            modal: true,
            maximizable: false,
            draggable: false,
            style: {
                width: '95vw',
                maxWidth: '1600px',
                height: '95dvh',
                maxHeight: '95dvh',
                display: 'flex',
                flexDirection: 'column'
            },
            contentStyle: {
                flex: '1 1 auto',
                minHeight: '0',
                overflow: 'hidden',
                padding: '0'
            },
            pt: {
                root: { style: { overflow: 'hidden' } },
                content: { style: { overflow: 'hidden' } }
            }
        },
        data: {
            workProcId: row.workProcId,
            procCd: form.procCd,
            itemCd: row.itemCd,
        },
        onClose: (event) => {
            selectedItem.value = []
            srhList();
        },
    })
}

const moveReq = () =>{
    //selectedItem.value
    if ( !selectedItem.value.length ) {
        vWarning("이동 요청할 항목을 선택해주세요.");
        return;
    }

    dialog.open(MoveReqPop, {
        props:{
            header: '이동 요청',
            modal: true,
            maximizable: false,
            draggable: false,
            style: {
                overflow: 'hidden'
            },
            pt: {
                root: { style: { overflow: 'hidden' } },
                content: { style: { overflow: 'auto' } }
            },
        },
        data: selectedItem.value,
        onClose:(event) => {
            selectedItem.value = []
            srhList();
        },
    })
}

// form
const srhList = async () =>{
    loading.value = true

    try{
        const params = {
                ...form
            }
        // api
        coatingList.value = await ApiProc.getProcList(params);
        selectedItem.value = []
    }catch(err){
        handleApiError(err)
    }finally{
        loading.value =false
    }
}

onMounted( async () => {
    areaCds.value = await ApiCommon.getCodeList('area')
    procStatuss.value = await ApiCommon.getCodeList('PROC_STATUS')
    const want = ["00", "31", "32", "99"];
    procStatuss.value = [
        { code: 'ALL', codeNm: '전체' },
        ...procStatuss.value
        .filter(v => want.includes(v.code))
        .map(v => ({
            ...v,
            codeNm: v.code === "31" ? "코팅중" : v.codeNm
        }))
    ]
})

const home = ref({
    icon: 'pi pi-home'
});
const items = ref([
    { label: '공정관리' },
    { label: '코팅' },
    { label: '코팅 작업지시 목록' },
]);

const downloadExcel = () =>{
  const cols = dt.value?.columns ?? [];

  if (!cols.length) {
    console.warn("No Columns Found");
    return;
  }
  exportToExcel(coatingList.value, "코팅 리스트", cols);
}


</script>

<style scoped>
::v-deep(.my-table .p-datatable-thead > tr > th) {
  background-color: #BCAAA4;
  color: white;
  font-size: 14px;
  text-align: center;
  font-family: monaco, Consolas;
  padding: 8px;
}
/* 데이터 셀 좌우 여백 축소 */
:deep(.my-table .p-datatable-tbody > tr > td) {
    padding-left: 2px;
    padding-right: 2px;
}

/* 헤더 셀 좌우 여백 축소 */
:deep(.my-table .p-datatable-thead > tr > th) {
    padding-left: 2px;
    padding-right: 2px;
}
</style>
