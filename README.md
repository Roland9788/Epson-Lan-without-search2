import sys
import socket
import time
from PyQt5.QtWidgets import (QApplication, QMainWindow, QWidget, QVBoxLayout,
                             QHBoxLayout, QLabel, QLineEdit, QPushButton,
                             QTabWidget, QMessageBox, QGroupBox)
from PyQt5.QtCore import Qt, QThread, pyqtSignal, QTimer
from PyQt5.QtGui import QFont

# ===========================
# Класс для управления проектором через TCP (ESC/VP.net)
# ===========================
class EpsonProjector:
    def __init__(self, ip, port=3629, timeout=3):
        self.ip = ip
        self.port = port
        self.timeout = timeout
        self.sock = None

    def _connect(self):
        """Устанавливает TCP-соединение"""
        try:
            self.sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
            self.sock.settimeout(self.timeout)
            self.sock.connect((self.ip, self.port))
            return True
        except Exception as e:
            print(f"Ошибка подключения: {e}")
            return False

    def _send_command(self, cmd):
        """Отправляет команду и возвращает ответ"""
        if not self.sock:
            if not self._connect():
                return None
        try:
            full_cmd = cmd + '\r'
            self.sock.send(full_cmd.encode('ascii'))
            time.sleep(0.2)
            response = self.sock.recv(1024).decode('ascii').strip()
            return response
        except Exception as e:
            print(f"Ошибка отправки: {e}")
            self.sock = None
            return None

    def close(self):
        """Закрывает соединение"""
        if self.sock:
            self.sock.close()
            self.sock = None

    def power_on(self):
        return self._send_command("PWR ON")

    def power_off(self):
        return self._send_command("PWR OFF")

    def get_power_status(self):
        resp = self._send_command("PWR?")
        if resp and resp.startswith("PWR="):
            return resp[4:].strip()
        return None

    def shutter_open(self):
        return self._send_command("SHUTTER OPEN")

    def shutter_close(self):
        return self._send_command("SHUTTER CLOSE")

    def get_shutter_status(self):
        resp = self._send_command("SHUTTER?")
        if resp and resp.startswith("SHUTTER="):
            return resp[8:].strip()
        return None


# ===========================
# Поток для фоновых операций управления
# ===========================
class ProjectorThread(QThread):
    result_signal = pyqtSignal(str, str)

    def __init__(self, projector, command):
        super().__init__()
        self.projector = projector
        self.command = command

    def run(self):
        result = None
        cmd_name = self.command
        try:
            if self.command == "power_on":
                result = self.projector.power_on()
                cmd_name = "Включение"
            elif self.command == "power_off":
                result = self.projector.power_off()
                cmd_name = "Выключение"
            elif self.command == "shutter_open":
                result = self.projector.shutter_open()
                cmd_name = "Открытие шторки"
            elif self.command == "shutter_close":
                result = self.projector.shutter_close()
                cmd_name = "Закрытие шторки"
            elif self.command == "get_power":
                status = self.projector.get_power_status()
                result = f"Статус питания: {status}" if status else "Не удалось получить статус"
                cmd_name = "Статус питания"
            elif self.command == "get_shutter":
                status = self.projector.get_shutter_status()
                result = f"Статус шторки: {status}" if status else "Не удалось получить статус"
                cmd_name = "Статус шторки"
            else:
                result = "Неизвестная команда"
        except Exception as e:
            result = f"Ошибка: {str(e)}"
        finally:
            self.projector.close()
        self.result_signal.emit(cmd_name, result)


# ===========================
# Главное окно
# ===========================
class MainWindow(QMainWindow):
    def __init__(self):
        super().__init__()
        self.projector = None
        self.thread = None
        self.projector_ip = None
        self.initUI()

    def initUI(self):
        self.setWindowTitle("Управление проектором Epson EB-G7800 (LAN)")
        self.setFixedSize(500, 400)

        central_widget = QWidget()
        self.setCentralWidget(central_widget)
        layout = QVBoxLayout(central_widget)

        tabs = QTabWidget()
        layout.addWidget(tabs)

        # ------------------- Вкладка 1: Настройка LAN -------------------
        tab1 = QWidget()
        tabs.addTab(tab1, "Подключение LAN")

        vbox1 = QVBoxLayout(tab1)

        # Группа настроек
        group = QGroupBox("Параметры подключения")
        vbox1.addWidget(group)
        grid = QVBoxLayout(group)

        # Информация о подключении
        info_label = QLabel("Подключите проектор к ноутбуку через Ethernet-кабель")
        info_label.setStyleSheet("font-weight: bold; color: #2196F3;")
        grid.addWidget(info_label)

        info_label2 = QLabel("Настройте на ноутбуке статический IP: 192.168.1.100")
        info_label2.setStyleSheet("color: gray;")
        grid.addWidget(info_label2)

        # Поле для ввода IP
        ip_layout = QHBoxLayout()
        ip_layout.addWidget(QLabel("IP-адрес проектора:"))
        self.ip_input = QLineEdit("192.168.1.50")
        self.ip_input.setPlaceholderText("Введите IP-адрес проектора")
        ip_layout.addWidget(self.ip_input)
        grid.addLayout(ip_layout)

        # Поле для порта
        port_layout = QHBoxLayout()
        port_layout.addWidget(QLabel("Порт:"))
        self.port_input = QLineEdit("3629")
        self.port_input.setPlaceholderText("3629")
        port_layout.addWidget(self.port_input)
        grid.addLayout(port_layout)

        # Кнопка подключиться
        self.connect_btn = QPushButton("🔗 Подключиться к проектору")
        self.connect_btn.setStyleSheet("background-color: #4CAF50; color: white; font-size: 14px; padding: 10px;")
        self.connect_btn.clicked.connect(self.connect_to_projector)
        grid.addWidget(self.connect_btn)

        # Кнопка отключиться
        self.disconnect_btn = QPushButton("🔌 Отключиться от проектора")
        self.disconnect_btn.setStyleSheet("background-color: #f44336; color: white; font-size: 14px; padding: 10px;")
        self.disconnect_btn.clicked.connect(self.disconnect_from_projector)
        self.disconnect_btn.setEnabled(False)
        grid.addWidget(self.disconnect_btn)

        # Статус подключения
        self.connection_status = QLabel("Статус: не подключен")
        self.connection_status.setStyleSheet("color: gray; font-weight: bold;")
        grid.addWidget(self.connection_status)

        # Лог
        log_label = QLabel("Лог подключения:")
        log_label.setStyleSheet("font-weight: bold; margin-top: 10px;")
        grid.addWidget(log_label)

        self.log_text = QTextEdit()
        self.log_text.setReadOnly(True)
        self.log_text.setMaximumHeight(100)
        self.log_text.setStyleSheet("background-color: #f8f8f8; font-family: monospace; font-size: 10px;")
        grid.addWidget(self.log_text)

        vbox1.addStretch()

        # ------------------- Вкладка 2: Питание -------------------
        tab2 = QWidget()
        tabs.addTab(tab2, "Питание")

        vbox2 = QVBoxLayout(tab2)
        vbox2.addStretch()

        self.power_on_btn = QPushButton("🟢 Включить проектор")
        self.power_on_btn.setStyleSheet("background-color: #4CAF50; color: white; font-size: 16px; padding: 10px;")
        self.power_on_btn.clicked.connect(lambda: self.execute_command("power_on"))
        self.power_on_btn.setEnabled(False)
        vbox2.addWidget(self.power_on_btn)

        self.power_off_btn = QPushButton("🔴 Выключить проектор")
        self.power_off_btn.setStyleSheet("background-color: #f44336; color: white; font-size: 16px; padding: 10px;")
        self.power_off_btn.clicked.connect(lambda: self.execute_command("power_off"))
        self.power_off_btn.setEnabled(False)
        vbox2.addWidget(self.power_off_btn)

        self.refresh_power_btn = QPushButton("Обновить статус питания")
        self.refresh_power_btn.clicked.connect(lambda: self.execute_command("get_power"))
        self.refresh_power_btn.setEnabled(False)
        vbox2.addWidget(self.refresh_power_btn)

        self.power_status_label = QLabel("Статус питания: неизвестно")
        self.power_status_label.setAlignment(Qt.AlignCenter)
        self.power_status_label.setStyleSheet("font-weight: bold;")
        vbox2.addWidget(self.power_status_label)

        vbox2.addStretch()

        # ------------------- Вкладка 3: Шторка -------------------
        tab3 = QWidget()
        tabs.addTab(tab3, "Шторка (Shutter)")

        vbox3 = QVBoxLayout(tab3)
        vbox3.addStretch()

        self.shutter_open_btn = QPushButton("📷 Открыть шторку (показать изображение)")
        self.shutter_open_btn.setStyleSheet("background-color: #2196F3; color: white; font-size: 14px; padding: 10px;")
        self.shutter_open_btn.clicked.connect(lambda: self.execute_command("shutter_open"))
        self.shutter_open_btn.setEnabled(False)
        vbox3.addWidget(self.shutter_open_btn)

        self.shutter_close_btn = QPushButton("🚫 Закрыть шторку (скрыть изображение)")
        self.shutter_close_btn.setStyleSheet("background-color: #FF9800; color: white; font-size: 14px; padding: 10px;")
        self.shutter_close_btn.clicked.connect(lambda: self.execute_command("shutter_close"))
        self.shutter_close_btn.setEnabled(False)
        vbox3.addWidget(self.shutter_close_btn)

        self.refresh_shutter_btn = QPushButton("Обновить статус шторки")
        self.refresh_shutter_btn.clicked.connect(lambda: self.execute_command("get_shutter"))
        self.refresh_shutter_btn.setEnabled(False)
        vbox3.addWidget(self.refresh_shutter_btn)

        self.shutter_status_label = QLabel("Статус шторки: неизвестно")
        self.shutter_status_label.setAlignment(Qt.AlignCenter)
        self.shutter_status_label.setStyleSheet("font-weight: bold;")
        vbox3.addWidget(self.shutter_status_label)

        vbox3.addStretch()

        # Строка состояния
        self.statusBar().showMessage("Готов. Введите IP-адрес проектора и нажмите 'Подключиться'.")

    # ---------- Методы подключения ----------
    def connect_to_projector(self):
        """Подключается к проектору по указанному IP"""
        ip = self.ip_input.text().strip()
        port_str = self.port_input.text().strip()

        if not ip:
            QMessageBox.warning(self, "Ошибка", "Введите IP-адрес проектора")
            return

        try:
            port = int(port_str) if port_str else 3629
        except ValueError:
            QMessageBox.warning(self, "Ошибка", "Порт должен быть числом")
            return

        # Проверяем формат IP
        parts = ip.split('.')
        if len(parts) != 4:
            QMessageBox.warning(self, "Ошибка", "Неверный формат IP-адреса")
            return
        for part in parts:
            try:
                num = int(part)
                if num < 0 or num > 255:
                    raise ValueError
            except ValueError:
                QMessageBox.warning(self, "Ошибка", "Неверный формат IP-адреса")
                return

        self.statusBar().showMessage(f"Подключение к {ip}:{port}...")
        self.log_text.append(f"⏳ Подключение к {ip}:{port}...")
        self.connect_btn.setEnabled(False)

        # Создаем объект проектора и проверяем подключение
        self.projector = EpsonProjector(ip, port)

        # Проверяем в отдельном потоке
        self.thread = ProjectorThread(self.projector, "get_power")
        self.thread.result_signal.connect(self.on_connect_result)
        self.thread.start()

    def on_connect_result(self, cmd_name, result):
        """Обрабатывает результат подключения"""
        if "Статус питания" in result and "Не удалось" not in result:
            # Успешное подключение
            self.projector_ip = self.ip_input.text().strip()
            self.connection_status.setText(f"✅ Подключено к {self.projector_ip}")
            self.connection_status.setStyleSheet("color: green; font-weight: bold;")
            self.log_text.append(f"✅ Успешно подключено к {self.projector_ip}")
            self.log_text.append(f"📊 {result}")

            # Активируем кнопки управления
            self.power_on_btn.setEnabled(True)
            self.power_off_btn.setEnabled(True)
            self.refresh_power_btn.setEnabled(True)
            self.shutter_open_btn.setEnabled(True)
            self.shutter_close_btn.setEnabled(True)
            self.refresh_shutter_btn.setEnabled(True)

            self.connect_btn.setEnabled(False)
            self.disconnect_btn.setEnabled(True)
            self.ip_input.setReadOnly(True)
            self.port_input.setReadOnly(True)

            self.statusBar().showMessage(f"Подключено к проектору {self.projector_ip}")

            # Получаем статус шторки
            QTimer.singleShot(500, lambda: self.execute_command("get_shutter"))

            # Обновляем статус питания в метке
            self.power_status_label.setText(result)
            if "ON" in result.upper():
                self.power_status_label.setStyleSheet("color: green; font-weight: bold;")
            elif "OFF" in result.upper() or "STANDBY" in result.upper():
                self.power_status_label.setStyleSheet("color: red; font-weight: bold;")
            else:
                self.power_status_label.setStyleSheet("color: orange; font-weight: bold;")

        else:
            # Ошибка подключения
            self.connection_status.setText("❌ Не удалось подключиться")
            self.connection_status.setStyleSheet("color: red; font-weight: bold;")
            self.log_text.append(f"❌ Ошибка: {result}")
            self.log_text.append("💡 Проверьте:")
            self.log_text.append("  - Кабель подключен")
            self.log_text.append("  - Проектор включен")
            self.log_text.append("  - IP-адрес верный")
            self.log_text.append("  - На ноутбуке настроен статический IP")
            self.statusBar().showMessage("Ошибка подключения")
            self.connect_btn.setEnabled(True)
            self.projector = None

    def disconnect_from_projector(self):
        """Отключается от проектора"""
        if self.projector:
            self.projector.close()
            self.projector = None

        self.projector_ip = None
        self.connection_status.setText("Статус: отключен")
        self.connection_status.setStyleSheet("color: gray; font-weight: bold;")
        self.log_text.append("🔌 Отключено от проектора")

        # Деактивируем кнопки управления
        self.power_on_btn.setEnabled(False)
        self.power_off_btn.setEnabled(False)
        self.refresh_power_btn.setEnabled(False)
        self.shutter_open_btn.setEnabled(False)
        self.shutter_close_btn.setEnabled(False)
        self.refresh_shutter_btn.setEnabled(False)

        self.connect_btn.setEnabled(True)
        self.disconnect_btn.setEnabled(False)
        self.ip_input.setReadOnly(False)
        self.port_input.setReadOnly(False)

        self.power_status_label.setText("Статус питания: неизвестно")
        self.power_status_label.setStyleSheet("font-weight: bold;")
        self.shutter_status_label.setText("Статус шторки: неизвестно")
        self.shutter_status_label.setStyleSheet("font-weight: bold;")

        self.statusBar().showMessage("Отключено")

    def execute_command(self, cmd):
        """Выполняет команду в отдельном потоке"""
        if not self.projector:
            QMessageBox.warning(self, "Ошибка", "Проектор не подключен")
            return

        if self.thread and self.thread.isRunning():
            QMessageBox.warning(self, "Занято", "Предыдущая команда еще выполняется")
            return

        self.thread = ProjectorThread(self.projector, cmd)
        self.thread.result_signal.connect(self.on_result)
        self.thread.start()
        self.statusBar().showMessage(f"Выполняется: {cmd}...")
        self.log_text.append(f"⏳ Выполняется: {cmd}...")

    def on_result(self, cmd_name, result):
        """Обрабатывает результат команды"""
        self.statusBar().showMessage(f"{cmd_name}: {result}")
        self.log_text.append(f"📊 {cmd_name}: {result}")

        if "питания" in result:
            if "ON" in result.upper():
                self.power_status_label.setText("Статус питания: ВКЛЮЧЕН")
                self.power_status_label.setStyleSheet("color: green; font-weight: bold;")
            elif "OFF" in result.upper() or "STANDBY" in result.upper():
                self.power_status_label.setText("Статус питания: ВЫКЛЮЧЕН (ожидание)")
                self.power_status_label.setStyleSheet("color: red; font-weight: bold;")
            else:
                self.power_status_label.setText(result)
                self.power_status_label.setStyleSheet("color: orange; font-weight: bold;")

        if "шторки" in result:
            if "OPEN" in result.upper():
                self.shutter_status_label.setText("Статус шторки: ОТКРЫТА (изображение видно)")
                self.shutter_status_label.setStyleSheet("color: green; font-weight: bold;")
            elif "CLOSE" in result.upper():
                self.shutter_status_label.setText("Статус шторки: ЗАКРЫТА (изображение скрыто)")
                self.shutter_status_label.setStyleSheet("color: red; font-weight: bold;")
            else:
                self.shutter_status_label.setText(result)
                self.shutter_status_label.setStyleSheet("color: orange; font-weight: bold;")


# ===========================
# Запуск
# ===========================
if __name__ == "__main__":
    app = QApplication(sys.argv)
    window = MainWindow()
    window.show()
    sys.exit(app.exec_())
