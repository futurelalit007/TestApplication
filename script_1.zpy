# Create database models for the Risk Management System

# Issue Model
issue_model_content = '''
const mongoose = require('mongoose');

const commentSchema = new mongoose.Schema({
  author: {
    type: String,
    required: true
  },
  authorId: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'User',
    required: true
  },
  text: {
    type: String,
    required: true,
    maxLength: 1000
  },
  createdAt: {
    type: Date,
    default: Date.now
  },
  isInternal: {
    type: Boolean,
    default: false
  }
}, { timestamps: true });

const attachmentSchema = new mongoose.Schema({
  filename: {
    type: String,
    required: true
  },
  originalName: {
    type: String,
    required: true
  },
  fileSize: {
    type: Number,
    required: true
  },
  mimeType: {
    type: String,
    required: true
  },
  uploadedBy: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'User',
    required: true
  },
  uploadedAt: {
    type: Date,
    default: Date.now
  }
});

const issueSchema = new mongoose.Schema({
  title: {
    type: String,
    required: true,
    trim: true,
    maxLength: 200
  },
  description: {
    type: String,
    required: true,
    maxLength: 2000
  },
  category: {
    type: String,
    required: true,
    enum: ['IT', 'Financial', 'Operational', 'HR', 'Marketing', 'Documentation', 'Compliance', 'Other']
  },
  priority: {
    type: String,
    required: true,
    enum: ['Low', 'Medium'],
    default: 'Low'
  },
  status: {
    type: String,
    required: true,
    enum: ['New', 'Assigned', 'In Progress', 'Under Review', 'Resolved', 'Closed'],
    default: 'New'
  },
  businessUnit: {
    type: String,
    required: true,
    enum: ['IT', 'Finance', 'Operations', 'HR', 'Marketing', 'Engineering', 'Legal', 'Other']
  },
  owner: {
    type: String,
    required: false
  },
  ownerId: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'User',
    required: false
  },
  createdBy: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'User',
    required: true
  },
  dueDate: {
    type: Date,
    required: true
  },
  estimatedImpact: {
    type: String,
    enum: ['Minimal', 'Low', 'Medium'],
    default: 'Minimal'
  },
  actualResolutionDate: {
    type: Date
  },
  tags: [{
    type: String,
    trim: true
  }],
  comments: [commentSchema],
  attachments: [attachmentSchema],
  
  // Integration fields
  heliosId: {
    type: String,
    unique: true,
    sparse: true
  },
  externalSystemIds: [{
    system: String,
    id: String
  }],
  
  // Workflow tracking
  workflowHistory: [{
    status: String,
    changedBy: {
      type: mongoose.Schema.Types.ObjectId,
      ref: 'User'
    },
    changedAt: {
      type: Date,
      default: Date.now
    },
    note: String
  }],
  
  // Metadata
  isArchived: {
    type: Boolean,
    default: false
  },
  archivedAt: {
    type: Date
  },
  
  // Tracking fields
  viewCount: {
    type: Number,
    default: 0
  },
  lastViewedAt: {
    type: Date
  }
}, { 
  timestamps: true,
  toJSON: { virtuals: true },
  toObject: { virtuals: true }
});

// Virtual for days since creation
issueSchema.virtual('daysSinceCreation').get(function() {
  return Math.floor((Date.now() - this.createdAt) / (1000 * 60 * 60 * 24));
});

// Virtual for days until due
issueSchema.virtual('daysUntilDue').get(function() {
  return Math.floor((this.dueDate - Date.now()) / (1000 * 60 * 60 * 24));
});

// Virtual for overdue status
issueSchema.virtual('isOverdue').get(function() {
  return this.dueDate < Date.now() && !['Resolved', 'Closed'].includes(this.status);
});

// Indexes for performance
issueSchema.index({ status: 1, businessUnit: 1 });
issueSchema.index({ dueDate: 1, status: 1 });
issueSchema.index({ createdAt: -1 });
issueSchema.index({ heliosId: 1 });
issueSchema.index({ 'tags': 1 });

// Pre-save middleware
issueSchema.pre('save', function(next) {
  if (this.isModified('status')) {
    this.workflowHistory.push({
      status: this.status,
      changedBy: this.ownerId || this.createdBy,
      note: `Status changed to ${this.status}`
    });
  }
  next();
});

module.exports = mongoose.model('Issue', issueSchema);
'''

# User Model
user_model_content = '''
const mongoose = require('mongoose');
const bcrypt = require('bcryptjs');

const notificationPreferencesSchema = new mongoose.Schema({
  emailNotifications: {
    type: Boolean,
    default: true
  },
  assignmentAlerts: {
    type: Boolean,
    default: true
  },
  dueDateReminders: {
    type: Boolean,
    default: true
  },
  statusUpdates: {
    type: Boolean,
    default: false
  }
});

const userSchema = new mongoose.Schema({
  name: {
    type: String,
    required: true,
    trim: true,
    maxLength: 100
  },
  email: {
    type: String,
    required: true,
    unique: true,
    lowercase: true,
    trim: true
  },
  password: {
    type: String,
    required: true,
    minLength: 8
  },
  role: {
    type: String,
    required: true,
    enum: ['Admin', 'Team Lead', 'Team Member', 'Viewer'],
    default: 'Team Member'
  },
  department: {
    type: String,
    required: true,
    enum: ['IT', 'Finance', 'Operations', 'HR', 'Marketing', 'Engineering', 'Legal', 'Other']
  },
  avatar: {
    type: String,
    maxLength: 10
  },
  
  // Profile information
  title: String,
  phone: String,
  manager: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'User'
  },
  
  // Settings
  preferences: notificationPreferencesSchema,
  timezone: {
    type: String,
    default: 'UTC'
  },
  language: {
    type: String,
    default: 'en'
  },
  
  // Status tracking
  isActive: {
    type: Boolean,
    default: true
  },
  lastLoginAt: {
    type: Date
  },
  loginCount: {
    type: Number,
    default: 0
  },
  
  // Password reset
  resetPasswordToken: String,
  resetPasswordExpires: Date,
  
  // Integration
  heliosUserId: {
    type: String,
    unique: true,
    sparse: true
  },
  externalIds: [{
    system: String,
    id: String
  }]
}, { 
  timestamps: true,
  toJSON: { 
    virtuals: true,
    transform: function(doc, ret) {
      delete ret.password;
      delete ret.resetPasswordToken;
      return ret;
    }
  }
});

// Virtual for user initials
userSchema.virtual('initials').get(function() {
  return this.name
    .split(' ')
    .map(name => name.charAt(0))
    .join('')
    .toUpperCase()
    .substring(0, 2);
});

// Index for email lookups
userSchema.index({ email: 1 });
userSchema.index({ department: 1, role: 1 });

// Pre-save middleware for password hashing
userSchema.pre('save', async function(next) {
  if (!this.isModified('password')) return next();
  
  try {
    const salt = await bcrypt.genSalt(12);
    this.password = await bcrypt.hash(this.password, salt);
    next();
  } catch (error) {
    next(error);
  }
});

// Method to check password
userSchema.methods.comparePassword = async function(candidatePassword) {
  return bcrypt.compare(candidatePassword, this.password);
};

// Method to generate reset token
userSchema.methods.generateResetToken = function() {
  const crypto = require('crypto');
  const token = crypto.randomBytes(32).toString('hex');
  
  this.resetPasswordToken = crypto.createHash('sha256').update(token).digest('hex');
  this.resetPasswordExpires = Date.now() + 10 * 60 * 1000; // 10 minutes
  
  return token;
};

module.exports = mongoose.model('User', userSchema);
'''

# Analytics Model
analytics_model_content = '''
const mongoose = require('mongoose');

const analyticsSchema = new mongoose.Schema({
  date: {
    type: Date,
    required: true,
    unique: true
  },
  
  // Issue metrics
  totalIssues: {
    type: Number,
    default: 0
  },
  newIssues: {
    type: Number,
    default: 0
  },
  resolvedIssues: {
    type: Number,
    default: 0
  },
  overdueIssues: {
    type: Number,
    default: 0
  },
  
  // Category breakdown
  issuesByCategory: {
    IT: { type: Number, default: 0 },
    Financial: { type: Number, default: 0 },
    Operational: { type: Number, default: 0 },
    HR: { type: Number, default: 0 },
    Marketing: { type: Number, default: 0 },
    Documentation: { type: Number, default: 0 },
    Compliance: { type: Number, default: 0 },
    Other: { type: Number, default: 0 }
  },
  
  // Business unit breakdown
  issuesByBusinessUnit: {
    IT: { type: Number, default: 0 },
    Finance: { type: Number, default: 0 },
    Operations: { type: Number, default: 0 },
    HR: { type: Number, default: 0 },
    Marketing: { type: Number, default: 0 },
    Engineering: { type: Number, default: 0 },
    Legal: { type: Number, default: 0 },
    Other: { type: Number, default: 0 }
  },
  
  // Performance metrics
  averageResolutionTime: {
    type: Number, // in hours
    default: 0
  },
  userEngagement: {
    activeUsers: { type: Number, default: 0 },
    totalLogins: { type: Number, default: 0 },
    newRegistrations: { type: Number, default: 0 }
  },
  
  // System health
  systemHealth: {
    uptime: { type: Number, default: 100 }, // percentage
    apiResponseTime: { type: Number, default: 0 }, // milliseconds
    errorRate: { type: Number, default: 0 } // percentage
  }
}, { 
  timestamps: true 
});

// Index for date queries
analyticsSchema.index({ date: -1 });

module.exports = mongoose.model('Analytics', analyticsSchema);
'''

print("Created MongoDB Models:")
print("1. Issue Model - Complete issue tracking with workflow, comments, attachments")
print("2. User Model - User management with roles, preferences, authentication")  
print("3. Analytics Model - Daily metrics and reporting data")
print("\nKey Features:")
print("- Comprehensive data validation")
print("- Mongoose virtuals for computed fields")
print("- Database indexes for performance")
print("- Integration support for external systems like Helios")
print("- Audit trail and workflow tracking")
print("- Security best practices (password hashing)")