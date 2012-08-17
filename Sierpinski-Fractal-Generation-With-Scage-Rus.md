Помимо создания игр, Scage может также использоваться для процедурной генерации двумерных изображений, подобно известному инструменту [Processing](http://ru.wikipedia.org/wiki/Processing). 

Пример ниже демонстрирует построение [фрактала Серпинского](http://ru.wikipedia.org/wiki/%D0%A2%D1%80%D0%B5%D1%83%D0%B3%D0%BE%D0%BB%D1%8C%D0%BD%D0%B8%D0%BA_%D0%A1%D0%B5%D1%80%D0%BF%D0%B8%D0%BD%D1%81%D0%BA%D0%BE%D0%B3%D0%BE):

    import net.scage.ScageScreenApp
    import net.scage.ScageLib._
    import net.scage.support.Vec

    case class Triangle(a:Vec, b:Vec, c:Vec)

    object SierpinskiTest extends ScageScreenApp("Sierpinski", 640, 480) {
      def subTriangles(t:Triangle) = {
        val Triangle(a, b, c) = t
        val d:Vec = (a + b)/2
        val e:Vec = (b + c)/2
        val f:Vec = (a + c)/2
        List(Triangle(a, d, f), Triangle(d, b, e), Triangle(f, e, c))
      }

      def generateTriangles(triangles:List[Triangle], levels:Int):List[Triangle] = {
        if(levels == 0) triangles
        else generateTriangles(triangles.map(subTriangles(_)).flatten, levels - 1)
      }

      def equilateralTriangle(center:Vec, size:Int):Triangle = {
        val a = Vec(center.x - size*math.sqrt(3), center.y - size)
        val b = Vec(center.x, center.y + 2*size)
        val c = Vec(center.x + size*math.sqrt(3), center.y - size)
        Triangle(a, b, c)
      }

      val triangles = generateTriangles(List(equilateralTriangle(windowCenter - Vec(0, 70), 150)), 6)

      render {
        triangles.foreach {
          case Triangle(a, b, c) =>
            drawPolygon(List(a,b,c), WHITE)
        }
      }
    }

![Sierpinski Screenshot](http://dl.dropbox.com/u/11297078/public_pics/sierpinsk.png)
