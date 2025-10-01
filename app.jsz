// Issue Management Portal JavaScript

// Application Data (from provided JSON)
const appData = {
  "users": [
    {"id": 1, "name": "John Smith", "email": "john.smith@company.com", "role": "Admin", "department": "IT", "avatar": "JS"},
    {"id": 2, "name": "Sarah Johnson", "email": "sarah.johnson@company.com", "role": "Team Lead", "department": "Finance", "avatar": "SJ"},
    {"id": 3, "name": "Mike Wilson", "email": "mike.wilson@company.com", "role": "Team Member", "department": "Operations", "avatar": "MW"},
    {"id": 4, "name": "Emily Davis", "email": "emily.davis@company.com", "role": "Team Lead", "department": "HR", "avatar": "ED"},
    {"id": 5, "name": "David Brown", "email": "david.brown@company.com", "role": "Team Member", "department": "Marketing", "avatar": "DB"}
  ],
  "issues": [
    {"id": 1, "title": "Update employee handbook formatting", "description": "Minor formatting inconsistencies in the employee handbook that need to be corrected", "category": "Documentation", "priority": "Low", "status": "New", "businessUnit": "HR", "owner": "Emily Davis", "createdDate": "2025-09-25", "dueDate": "2025-10-15", "estimatedImpact": "Minimal", "tags": ["documentation", "formatting"], "comments": []},
    {"id": 2, "title": "Optimize email signature template", "description": "Current email signature template could be more visually appealing and consistent across teams", "category": "IT", "priority": "Low", "status": "In Progress", "businessUnit": "IT", "owner": "John Smith", "createdDate": "2025-09-20", "dueDate": "2025-10-10", "estimatedImpact": "Low", "tags": ["email", "branding"], "comments": [{"author": "John Smith", "date": "2025-09-21", "text": "Started working on new template design"}]},
    {"id": 3, "title": "Review quarterly expense categories", "description": "Some expense categories might benefit from reorganization for better tracking", "category": "Financial", "priority": "Medium", "status": "Assigned", "businessUnit": "Finance", "owner": "Sarah Johnson", "createdDate": "2025-09-18", "dueDate": "2025-10-20", "estimatedImpact": "Medium", "tags": ["expenses", "reporting"], "comments": []},
    {"id": 4, "title": "Update office supply vendor list", "description": "Vendor list needs minor updates with new contact information", "category": "Operational", "priority": "Low", "status": "New", "businessUnit": "Operations", "owner": "Mike Wilson", "createdDate": "2025-09-28", "dueDate": "2025-11-01", "estimatedImpact": "Minimal", "tags": ["vendors", "supplies"], "comments": []},
    {"id": 5, "title": "Social media posting schedule optimization", "description": "Current posting schedule could be optimized based on engagement metrics", "category": "Marketing", "priority": "Low", "status": "Under Review", "businessUnit": "Marketing", "owner": "David Brown", "createdDate": "2025-09-15", "dueDate": "2025-10-05", "estimatedImpact": "Low", "tags": ["social-media", "optimization"], "comments": [{"author": "David Brown", "date": "2025-09-16", "text": "Analyzed engagement data, proposing schedule changes"}]},
    {"id": 6, "title": "Conference room booking system minor improvements", "description": "Small usability improvements for the conference room booking interface", "category": "IT", "priority": "Low", "status": "Resolved", "businessUnit": "IT", "owner": "John Smith", "createdDate": "2025-08-30", "dueDate": "2025-09-25", "estimatedImpact": "Low", "tags": ["booking", "usability"], "comments": [{"author": "John Smith", "date": "2025-09-24", "text": "Implemented requested changes, testing in progress"}]},
    {"id": 7, "title": "Employee satisfaction survey follow-up", "description": "Minor follow-up actions based on recent employee survey feedback", "category": "HR", "priority": "Medium", "status": "In Progress", "businessUnit": "HR", "owner": "Emily Davis", "createdDate": "2025-09-12", "dueDate": "2025-10-12", "estimatedImpact": "Medium", "tags": ["survey", "employee-satisfaction"], "comments": []},
    {"id": 8, "title": "Printer maintenance schedule update", "description": "Update the maintenance schedule for office printers to improve efficiency", "category": "Operational", "priority": "Low", "status": "Assigned", "businessUnit": "Operations", "owner": "Mike Wilson", "createdDate": "2025-09-22", "dueDate": "2025-10-22", "estimatedImpact": "Minimal", "tags": ["maintenance", "equipment"], "comments": []},
    {"id": 9, "title": "Website footer links verification", "description": "Verify and update footer links on company website", "category": "Marketing", "priority": "Low", "status": "New", "businessUnit": "Marketing", "owner": "David Brown", "createdDate": "2025-09-26", "dueDate": "2025-10-26", "estimatedImpact": "Minimal", "tags": ["website", "links"], "comments": []},
    {"id": 10, "title": "Software license tracking improvements", "description": "Minor improvements to software license tracking spreadsheet", "category": "IT", "priority": "Low", "status": "In Progress", "businessUnit": "IT", "owner": "John Smith", "createdDate": "2025-09-14", "dueDate": "2025-10-14", "estimatedImpact": "Low", "tags": ["licenses", "tracking"], "comments": [{"author": "John Smith", "date": "2025-09-15", "text": "Added new columns for better categorization"}]}
  ],
  "categories": ["IT", "Financial", "Operational", "HR", "Marketing", "Documentation", "Compliance"],
  "businessUnits": ["IT", "Finance", "Operations", "HR", "Marketing", "Engineering", "Legal"],
  "statuses": ["New", "Assigned", "In Progress", "Under Review", "Resolved", "Closed"],
  "priorities": ["Low", "Medium"],
  "heliosIntegration": {
    "status": "Connected",
    "lastSync": "2025-09-29T19:30:00Z",
    "syncedIssues": 45,
    "pendingSync": 3,
    "apiVersion": "v2.1",
    "webhookStatus": "Active"
  },
  "analytics": {
    "totalIssues": 10,
    "overdueIssues": 1,
    "resolvedThisMonth": 8,
    "averageResolutionDays": 12,
    "issuesByCategory": {
      "IT": 3,
      "Financial": 1,
      "Operational": 2,
      "Marketing": 2,
      "HR": 1,
      "Documentation": 1
    },
    "issuesByStatus": {
      "New": 3,
      "Assigned": 2,
      "In Progress": 3,
      "Under Review": 1,
      "Resolved": 1,
      "Closed": 0
    },
    "trendData": [
      {"month": "Apr 2025", "created": 15, "resolved": 12},
      {"month": "May 2025", "created": 18, "resolved": 16},
      {"month": "Jun 2025", "created": 12, "resolved": 14},
      {"month": "Jul 2025", "created": 20, "resolved": 18},
      {"month": "Aug 2025", "created": 14, "resolved": 15},
      {"month": "Sep 2025", "created": 16, "resolved": 13}
    ]
  }
};

// Global state
let currentView = 'dashboard';
let filteredIssues = [...appData.issues];
let editingIssueId = null;
let nextIssueId = 11;

// Utility functions
function formatDate(dateString) {
    const date = new Date(dateString);
    return date.toLocaleDateString('en-US', { 
        year: 'numeric', 
        month: 'short', 
        day: 'numeric' 
    });
}

function isOverdue(dueDate) {
    const today = new Date();
    const due = new Date(dueDate);
    return due < today;
}

function getStatusClass(status) {
    return status.toLowerCase().replace(/\s+/g, '-');
}

function getPriorityClass(priority) {
    return priority.toLowerCase();
}

function showNotification(message, type = 'info') {
    const notification = document.createElement('div');
    notification.className = `notification ${type}`;
    notification.innerHTML = `
        <div style="font-weight: 500; margin-bottom: 4px;">${type.charAt(0).toUpperCase() + type.slice(1)}</div>
        <div>${message}</div>
    `;
    
    document.getElementById('notifications').appendChild(notification);
    
    setTimeout(() => {
        notification.remove();
    }, 5000);
}

// Navigation functions
function initNavigation() {
    const navItems = document.querySelectorAll('.nav-item');
    navItems.forEach(item => {
        item.addEventListener('click', (e) => {
            const view = e.target.dataset.view;
            switchView(view);
        });
    });
}

function switchView(view) {
    // Update navigation
    document.querySelectorAll('.nav-item').forEach(item => {
        item.classList.toggle('active', item.dataset.view === view);
    });
    
    // Update views
    document.querySelectorAll('.view').forEach(viewEl => {
        viewEl.classList.toggle('active', viewEl.id === `${view}-view`);
    });
    
    currentView = view;
    
    // Initialize view-specific content
    switch(view) {
        case 'dashboard':
            initDashboard();
            break;
        case 'issues':
            initIssues();
            break;
        case 'analytics':
            initAnalytics();
            break;
        case 'integration':
            initIntegration();
            break;
        case 'admin':
            initAdmin();
            break;
    }
}

// Dashboard functions
function initDashboard() {
    updateKPICards();
    updateRecentActivity();
    initStatusChart();
}

function updateKPICards() {
    const activeIssues = appData.issues.filter(issue => issue.status !== 'Resolved' && issue.status !== 'Closed');
    const overdueIssues = activeIssues.filter(issue => isOverdue(issue.dueDate));
    
    document.getElementById('total-issues').textContent = activeIssues.length;
    document.getElementById('overdue-issues').textContent = overdueIssues.length;
    document.getElementById('resolved-month').textContent = appData.analytics.resolvedThisMonth;
    document.getElementById('avg-resolution').textContent = `${appData.analytics.averageResolutionDays} days`;
}

function updateRecentActivity() {
    const activityContainer = document.getElementById('recent-activity');
    const recentIssues = appData.issues.slice(-5).reverse();
    
    activityContainer.innerHTML = recentIssues.map(issue => `
        <div class="activity-item">
            <div class="activity-icon ${getStatusClass(issue.status)}">
                ${issue.status === 'Resolved' ? '✓' : issue.status === 'In Progress' ? '⚡' : '◯'}
            </div>
            <div class="activity-content">
                <div class="activity-title">${issue.title}</div>
                <div class="activity-meta">${issue.owner} • ${formatDate(issue.createdDate)}</div>
            </div>
        </div>
    `).join('');
}

function initStatusChart() {
    const ctx = document.getElementById('status-chart').getContext('2d');
    const statusData = appData.analytics.issuesByStatus;
    
    new Chart(ctx, {
        type: 'doughnut',
        data: {
            labels: Object.keys(statusData),
            datasets: [{
                data: Object.values(statusData),
                backgroundColor: ['#1FB8CD', '#FFC185', '#B4413C', '#ECEBD5', '#5D878F', '#DB4545']
            }]
        },
        options: {
            responsive: true,
            maintainAspectRatio: false,
            plugins: {
                legend: {
                    position: 'bottom'
                }
            }
        }
    });
}

// Issues management functions
function initIssues() {
    renderIssuesTable();
    initFilters();
}

function renderIssuesTable() {
    const tbody = document.getElementById('issues-table-body');
    tbody.innerHTML = filteredIssues.map(issue => `
        <tr>
            <td>#${issue.id}</td>
            <td>
                <div style="font-weight: 500;">${issue.title}</div>
                <div style="font-size: 12px; color: var(--color-text-secondary);">${issue.description.substring(0, 60)}...</div>
            </td>
            <td><span class="status-badge ${getStatusClass(issue.status)}">${issue.status}</span></td>
            <td><span class="priority-badge ${getPriorityClass(issue.priority)}">${issue.priority}</span></td>
            <td>${issue.category}</td>
            <td>${issue.owner}</td>
            <td>
                <span style="color: ${isOverdue(issue.dueDate) ? 'var(--color-error)' : 'var(--color-text)'};">
                    ${formatDate(issue.dueDate)}
                    ${isOverdue(issue.dueDate) ? ' ⚠️' : ''}
                </span>
            </td>
            <td>
                <div class="action-buttons">
                    <button class="action-btn edit" onclick="editIssue(${issue.id})">Edit</button>
                    <button class="action-btn delete" onclick="deleteIssue(${issue.id})">Delete</button>
                </div>
            </td>
        </tr>
    `).join('');
}

function initFilters() {
    const filterBtn = document.getElementById('filter-btn');
    const filtersPanel = document.getElementById('filters-panel');
    const clearFilters = document.getElementById('clear-filters');
    
    filterBtn.addEventListener('click', () => {
        filtersPanel.classList.toggle('hidden');
    });
    
    // Filter event listeners
    ['status-filter', 'category-filter', 'unit-filter'].forEach(filterId => {
        document.getElementById(filterId).addEventListener('change', applyFilters);
    });
    
    clearFilters.addEventListener('click', () => {
        document.getElementById('status-filter').value = '';
        document.getElementById('category-filter').value = '';
        document.getElementById('unit-filter').value = '';
        applyFilters();
    });
    
    // Export functionality
    document.getElementById('export-btn').addEventListener('click', exportIssues);
}

function applyFilters() {
    const statusFilter = document.getElementById('status-filter').value;
    const categoryFilter = document.getElementById('category-filter').value;
    const unitFilter = document.getElementById('unit-filter').value;
    
    filteredIssues = appData.issues.filter(issue => {
        return (!statusFilter || issue.status === statusFilter) &&
               (!categoryFilter || issue.category === categoryFilter) &&
               (!unitFilter || issue.businessUnit === unitFilter);
    });
    
    renderIssuesTable();
}

function exportIssues() {
    const dataStr = JSON.stringify(filteredIssues, null, 2);
    const dataUri = 'data:application/json;charset=utf-8,'+ encodeURIComponent(dataStr);
    
    const exportFileDefaultName = 'issues-export.json';
    const linkElement = document.createElement('a');
    linkElement.setAttribute('href', dataUri);
    linkElement.setAttribute('download', exportFileDefaultName);
    linkElement.click();
    
    showNotification('Issues exported successfully', 'success');
}

function editIssue(id) {
    editingIssueId = id;
    const issue = appData.issues.find(i => i.id === id);
    
    document.getElementById('modal-title').textContent = 'Edit Issue';
    document.getElementById('issue-title').value = issue.title;
    document.getElementById('issue-description').value = issue.description;
    document.getElementById('issue-category').value = issue.category;
    document.getElementById('issue-priority').value = issue.priority;
    document.getElementById('issue-unit').value = issue.businessUnit;
    document.getElementById('issue-impact').value = issue.estimatedImpact;
    document.getElementById('issue-owner').value = issue.owner;
    document.getElementById('issue-due-date').value = issue.dueDate;
    
    document.getElementById('issue-modal').classList.remove('hidden');
}

function deleteIssue(id) {
    if (confirm('Are you sure you want to delete this issue?')) {
        const index = appData.issues.findIndex(i => i.id === id);
        if (index !== -1) {
            appData.issues.splice(index, 1);
            applyFilters();
            showNotification('Issue deleted successfully', 'success');
        }
    }
}

// Analytics functions
function initAnalytics() {
    initTrendChart();
    initCategoryChart();
}

function initTrendChart() {
    const ctx = document.getElementById('trend-chart').getContext('2d');
    const trendData = appData.analytics.trendData;
    
    new Chart(ctx, {
        type: 'line',
        data: {
            labels: trendData.map(d => d.month),
            datasets: [{
                label: 'Created',
                data: trendData.map(d => d.created),
                borderColor: '#1FB8CD',
                backgroundColor: 'rgba(31, 184, 205, 0.1)',
                tension: 0.4
            }, {
                label: 'Resolved',
                data: trendData.map(d => d.resolved),
                borderColor: '#FFC185',
                backgroundColor: 'rgba(255, 193, 133, 0.1)',
                tension: 0.4
            }]
        },
        options: {
            responsive: true,
            maintainAspectRatio: false,
            scales: {
                y: {
                    beginAtZero: true
                }
            }
        }
    });
}

function initCategoryChart() {
    const ctx = document.getElementById('category-chart').getContext('2d');
    const categoryData = appData.analytics.issuesByCategory;
    
    new Chart(ctx, {
        type: 'bar',
        data: {
            labels: Object.keys(categoryData),
            datasets: [{
                data: Object.values(categoryData),
                backgroundColor: ['#1FB8CD', '#FFC185', '#B4413C', '#ECEBD5', '#5D878F', '#DB4545', '#D2BA4C']
            }]
        },
        options: {
            responsive: true,
            maintainAspectRatio: false,
            plugins: {
                legend: {
                    display: false
                }
            },
            scales: {
                y: {
                    beginAtZero: true
                }
            }
        }
    });
}

// Integration functions
function initIntegration() {
    document.getElementById('sync-helios').addEventListener('click', syncHelios);
}

function syncHelios() {
    showNotification('Starting sync with Helios...', 'info');
    
    // Simulate API call
    setTimeout(() => {
        showNotification('Sync completed successfully', 'success');
    }, 2000);
}

// Admin functions
function initAdmin() {
    renderUsersTable();
}

function renderUsersTable() {
    const tbody = document.getElementById('users-table-body');
    tbody.innerHTML = appData.users.map(user => `
        <tr>
            <td>
                <div style="display: flex; align-items: center; gap: 12px;">
                    <div class="user-avatar" style="width: 24px; height: 24px; font-size: 10px;">${user.avatar}</div>
                    ${user.name}
                </div>
            </td>
            <td>${user.email}</td>
            <td><span class="status-badge info">${user.role}</span></td>
            <td>${user.department}</td>
            <td>
                <div class="action-buttons">
                    <button class="action-btn edit">Edit</button>
                    <button class="action-btn delete">Delete</button>
                </div>
            </td>
        </tr>
    `).join('');
}

// Modal functions
function initModal() {
    const modal = document.getElementById('issue-modal');
    const closeBtn = document.getElementById('close-modal');
    const cancelBtn = document.getElementById('cancel-issue');
    const form = document.getElementById('issue-form');
    
    // Add issue buttons
    document.getElementById('add-issue-btn').addEventListener('click', openNewIssueModal);
    document.getElementById('add-issue-btn-2').addEventListener('click', openNewIssueModal);
    
    closeBtn.addEventListener('click', closeModal);
    cancelBtn.addEventListener('click', closeModal);
    
    modal.addEventListener('click', (e) => {
        if (e.target === modal) {
            closeModal();
        }
    });
    
    form.addEventListener('submit', handleIssueSubmit);
}

function openNewIssueModal() {
    editingIssueId = null;
    document.getElementById('modal-title').textContent = 'Add New Issue';
    document.getElementById('issue-form').reset();
    
    // Set default due date (2 weeks from now)
    const defaultDueDate = new Date();
    defaultDueDate.setDate(defaultDueDate.getDate() + 14);
    document.getElementById('issue-due-date').value = defaultDueDate.toISOString().split('T')[0];
    
    document.getElementById('issue-modal').classList.remove('hidden');
}

function closeModal() {
    document.getElementById('issue-modal').classList.add('hidden');
    editingIssueId = null;
}

function handleIssueSubmit(e) {
    e.preventDefault();
    
    const formData = {
        title: document.getElementById('issue-title').value,
        description: document.getElementById('issue-description').value,
        category: document.getElementById('issue-category').value,
        priority: document.getElementById('issue-priority').value,
        businessUnit: document.getElementById('issue-unit').value,
        estimatedImpact: document.getElementById('issue-impact').value,
        owner: document.getElementById('issue-owner').value,
        dueDate: document.getElementById('issue-due-date').value
    };
    
    if (editingIssueId) {
        // Update existing issue
        const issue = appData.issues.find(i => i.id === editingIssueId);
        Object.assign(issue, formData);
        showNotification('Issue updated successfully', 'success');
    } else {
        // Create new issue
        const newIssue = {
            id: nextIssueId++,
            ...formData,
            status: 'New',
            createdDate: new Date().toISOString().split('T')[0],
            tags: [],
            comments: []
        };
        appData.issues.push(newIssue);
        showNotification('Issue created successfully', 'success');
    }
    
    closeModal();
    
    // Refresh current view
    if (currentView === 'issues') {
        applyFilters();
    } else if (currentView === 'dashboard') {
        updateKPICards();
        updateRecentActivity();
    }
}

// Theme toggle
function initThemeToggle() {
    const themeToggle = document.getElementById('theme-toggle');
    themeToggle.addEventListener('click', () => {
        const currentTheme = document.documentElement.getAttribute('data-color-scheme');
        const newTheme = currentTheme === 'dark' ? 'light' : 'dark';
        
        document.documentElement.setAttribute('data-color-scheme', newTheme);
        themeToggle.textContent = newTheme === 'dark' ? '☀️' : '🌙';
    });
}

// Analytics export
function initAnalyticsExport() {
    document.getElementById('export-analytics').addEventListener('click', () => {
        const analyticsData = {
            exportDate: new Date().toISOString(),
            period: document.getElementById('analytics-period').value,
            data: appData.analytics
        };
        
        const dataStr = JSON.stringify(analyticsData, null, 2);
        const dataUri = 'data:application/json;charset=utf-8,'+ encodeURIComponent(dataStr);
        
        const exportFileDefaultName = 'analytics-report.json';
        const linkElement = document.createElement('a');
        linkElement.setAttribute('href', dataUri);
        linkElement.setAttribute('download', exportFileDefaultName);
        linkElement.click();
        
        showNotification('Analytics report exported successfully', 'success');
    });
}

// Initialize application
document.addEventListener('DOMContentLoaded', () => {
    initNavigation();
    initModal();
    initThemeToggle();
    initAnalyticsExport();
    
    // Initialize dashboard by default
    switchView('dashboard');
    
    console.log('Issue Management Portal initialized successfully');
});