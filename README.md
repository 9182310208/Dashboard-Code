import { useState } from "react";

export default function LearningDashboard() {
  const [activeCourse, setActiveCourse] = useState(null);

  const courses = [
    {
      id: 1,
      title: "Introduction to Programming",
      description:
        "Learn the basics of programming, including variables, loops, and functions.",
    },
    {
      id: 2,
      title: "Web Development Fundamentals",
      description:
        "Understand HTML, CSS, and JavaScript to build your first web pages.",
    },
    {
      id: 3,
      title: "Data Structures & Algorithms",
      description:
        "Explore arrays, linked lists, sorting, and searching algorithms.",
    },
  ];

  return (
    <div className="min-h-screen bg-gray-100 p-6">
      <div className="max-w-3xl mx-auto">
        <h1 className="text-3xl font-bold mb-6 text-center">
          Learning Dashboard
        </h1>

        <div className="space-y-4">
          {courses.map((course) => (
            <div
              key={course.id}
              className="bg-white shadow-md rounded-2xl p-4 cursor-pointer hover:shadow-lg transition"
            >
              <div
                className="flex justify-between items-center"
                onClick={() =>
                  setActiveCourse(activeCourse === course.id ? null : course.id)
                }
              >
                <h2 className="text-xl font-semibold">{course.title}</h2>
                <span className="text-gray-500">
                  {activeCourse === course.id ? "-" : "+"}
                </span>
              </div>

              {activeCourse === course.id && (
                <div className="mt-3 text-gray-700">
                  <p>{course.description}</p>
                  <button className="mt-4 bg-blue-600 text-white px-4 py-2 rounded-xl hover:bg-blue-700 transition">
                    Start Quiz
                  </button>
                </div>
              )}
            </div>
          ))}
        </div>
      </div>
    </div>
  );
}
